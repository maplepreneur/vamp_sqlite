# vamp_sqlite

A Blood 0.0.24 adapter for the `sql.Db` interface. Choose stock system SQLite or [sqlite-multiwriter 0.7.0](https://github.com/sqliteai/sqlite-multiwriter/tree/2386edd1ed5133d727dc033c0b7fb9f2092b834b) explicitly. Each worker opens an independent native connection. Application queries, migrations and transactions use Blood's existing `sql` package.

This is an experimental, opt-in adapter. It does not change a generated app's existing SQLite backend or convert its databases. Start with disposable local files and keep a tested backup before evaluating a copy of an existing database.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Select a mode explicitly and evaluate the optional multi-writer module on a separate database.

The tested host is 64-bit Linux with thread-safe system SQLite 3.54.1, extension loading enabled, a C compiler, Make and Git. The adapter links `libsqlite3`. It uses the upstream loadable module separately. Use a trusted local directory for that module. A path chosen by an HTTP request, tenant or job would allow native code execution.

From the application directory, install the adapter and keep `package.lock` under version control.

```sh
blood pkg add github:VampiricHQ/vamp_sqlite@v0.0.1 --caps Clock --allow-ffi
blood check
```

The application needs the Blood `sql` package too. Generated Vampiric apps already use it. Review the explicit FFI grant because native libraries can access the host outside Blood's normal effects.

For either multiwriter mode, build the pinned upstream source in a separate directory. The upstream project supplies all of the native source. This repository contains Blood bindings only.

```sh
build=$(mktemp -d)
git clone --depth 1 --branch 0.7.0 https://github.com/sqliteai/sqlite-multiwriter.git "$build/engine"
test "$(git -C "$build/engine" rev-parse HEAD)" = 2386edd1ed5133d727dc033c0b7fb9f2092b834b &&
  make -C "$build/engine" extension
export VAMP_SQLITE_EXTENSION="$build/engine/dist/multiwriter.so"
```

The test suite reads `VAMP_SQLITE_EXTENSION`. An application chooses its own trusted configuration source. Call `vamp_sqlite.install(path)` once per process at startup **before** starting workers. A private bootstrap connection loads the module, disables loading and checks its version. Treat any failure as fatal and restart after fixing the configuration. The VFS remains registered for the process lifetime. Each multiwriter open also checks the VFS-specific transaction file control. Missing multiwriter support fails the open.

## Select a mode

| Mode | Deployment | Connection settings |
| --- | --- | --- |
| `.Stock` | Stock WAL baseline with a single writer | No module or `install` needed |
| `.Multiwriter` | Multiple connections inside one process | `vfs=multiwriter&mw=1&mw_rebase=1` |
| `.Processes` | Multiple processes using one local file | Same settings plus `mw_mp=1` for cross-process coordination |

All modes use WAL, `synchronous=FULL`, foreign keys and `busy_timeout=0`. Supply a plain file path, without URI syntax or parameters. The adapter constructs the URI for you. Use one mode for **every** client of a given file, including migration, worker, inspection and backup tools. Never open a live multiwriter database with a stock SQLite client. Keep the `-mw` sidecar and its segments with the database. Use a local filesystem. Review the [upstream operating limits](https://github.com/sqliteai/sqlite-multiwriter/tree/2386edd1ed5133d727dc033c0b7fb9f2092b834b#limits) before deploying.

## Run a transaction

The startup example below is for one worker with an existing inventory table. For a worker pool, move `install` to the single startup path and provide `Open` separately inside each worker. Each layer releases its connection at scope exit.

Blood permits a direct dependency's native provider in `main` or a test with the `--allow-ffi` grant above. To provide `Open` inside a helper such as `start` below, also declare `ffi: Ffi { symbols: [] }` in the application's `package.blood` if it has no FFI declaration yet. Keep all existing symbol grants. Application helpers that only request `sql.Db`, such as `reserve_one`, can stay independent of FFI.

```blood
priv fn reserve_one(id: i64) -> i64 needs { sql.Db } fails { sql.Error } {
    sql.tx_retry_write(4, |mut tx: sql.Tx| -> Result<i64, sql.Error> {
        try tx.exec(sql"UPDATE inventory SET available = available - 1
                        WHERE id = $id AND available > 0")
    })?
}

priv fn start(module_path: str, db_path: str) -> i64 needs { vamp_sqlite.Native } fails { sql.Error } {
    vamp_sqlite.install(module_path)?
    provide { vamp_sqlite.Open(db_path, .Multiwriter) } {
        reserve_one(42)?
    }
}
```

Provide `vamp_sqlite.Native` at the application's native entry point. Use the affected row count to distinguish a reservation from an unavailable item. The typed SQL interpolations bind values via SQLite's parameter API. Integer, boolean, real, UTF-8 text, byte strings and nulls are supported. Use `sql.exec_script` only for trusted setup SQL. Let `sql.tx`, `sql.tx_write` or `sql.tx_retry_write` control transaction boundaries. The adapter prepares each statement on demand and does not cache prepared statements.

## Contention and correctness

* A multiwriter connection can stage changes while another writer has an open transaction. Publication orders the commits. The [engine's design](https://github.com/sqliteai/sqlite-multiwriter/blob/2386edd1ed5133d727dc033c0b7fb9f2092b834b/docs/design.md) uses private WALs and validates snapshots, with first-committer-wins conflicts. Its optional rebase can resolve some page collisions between separate records. Hot rows and conflicting reads can still force retries.
* The adapter maps SQLite busy, locked and busy-snapshot results to `sql.Error.Busy`. On a retryable failure, roll back and rerun the **entire transaction**, including its reads. The example permits four total attempts using Blood's retry helper. Keep expensive independent computation outside the transaction. Keep external side effects out of retries. For long contention, apply a bounded backoff and a request deadline in your application.
* One shared layer serializes access to its connection and checks transaction ID and task ownership. Separate layers allow parallel writers. A zero busy timeout avoids SQLite's busy-handler sleeps. Calls are synchronous and can still wait on disk, the VFS, synchronization, schema changes or the operating system. Plan worker capacity accordingly.
* [Marco Bambini's explanation](https://marcobambini.substack.com/p/we-solved-sqlites-single-writer-limitation) describes the VFS approach used here. [Turso's concurrent writes](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes) use a separate engine with MVCC. This package implements the SQLite VFS approach. Benchmark your own read/write mix, durability settings, tail latency and conflict rates before making a performance claim.

## Verify

In this repository, with the module path exported, run the following.

```sh
blood check --frozen
blood lint
blood test --engine native
```

The tests use temporary databases. They contrast stock WAL writer contention with overlapping independent transactions in both multiwriter modes, then trigger a same-row conflict, retry and reopen the file for integrity checks. They cover parameter binding, migrations, task isolation, read-only transactions and failures. The `.Processes` package test opens two connections in one process. Validate your actual multi-process topology separately.
