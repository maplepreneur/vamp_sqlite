Choose Vampiric SQLite when you want to evaluate the system SQLite library or compare an experimental multi-writer configuration with ordinary SQLite. Generated SQLite apps can keep using their existing connection. Adding this adapter gives you an explicit choice for each new connection.

## Check the host and select a mode

There is no local setup prompt. The adapter leaves existing connections alone. Choose a fresh file for experiments and load the optional multi-writer module only when testing that mode.

Install a thread-safe system SQLite library with development files for `libsqlite3`. The package uses native bindings through the FFI grant. For the first test, use stock SQLite on a disposable local file. Stock mode needs no extra module.

After `vamp add sqlite`, inspect the mode helper in `app/services/vamp_sqlite.blood`. The default `extension_sqlite_mode()` returns `.Stock`. The adapter enables write-ahead logging and foreign keys, sets synchronous writes to FULL and uses a zero busy timeout.

## Reserve the last ticket

A single guarded update lets the caller distinguish a successful reservation from a sold-out event. Add this helper and test to a Blood test file under your application's namespace.

```blood
priv fn reserve_one(id: i64) -> i64 needs { sql.Db } fails { sql.Error } {
    sql.tx_retry_write(4, |mut tx: sql.Tx| -> Result<i64, sql.Error> {
        try tx.exec(sql"UPDATE events SET seats = seats - 1
                        WHERE id = $id AND seats > 0")
    })?
}

test "sell the last seat once" {
    provide { vamp_sqlite.Native, std.sys.Clock.Live,
              std.sys.SystemFs, std.sys.SystemEnv } {
        let dir = std.r#test.TempDir.new()?
        defer dir.close_quiet()
        let file = dir.join("tickets.sqlite3")?
        provide { vamp_sqlite.Open(file, .Stock) } {
            let _ = sql"CREATE TABLE events (id INTEGER PRIMARY KEY,
                seats INTEGER NOT NULL)".exec()?
            let _ = sql"INSERT INTO events VALUES (7, 1)".exec()?
            assert reserve_one(7)? == 1
            assert reserve_one(7)? == 0
        }
    }
}
```

Run `blood test --engine native`. The helper permits four total attempts. A retry repeats the entire transaction, including its reads. Send confirmation email only after a successful commit.

## Compare concurrent writers

Build the [pinned multi-writer module](https://github.com/VampiricHQ/vamp_sqlite/tree/v0.0.1#install) and call `extension_sqlite_install` once with a trusted absolute module path at startup. Open a separate connection per worker. Choose `.Multiwriter` for several connections in one process or `.Processes` for several processes on the same machine.

Use a fresh file for each mode. Every client of a file, including migration and backup tools, must use that mode. Keep the sidecar files together. Repeat the reservation with two workers competing for the final seat and verify that exactly one update succeeds.
