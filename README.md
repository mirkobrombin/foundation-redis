# redis

A client for Redis and the servers that speak like it, for Foundation programs.

- `At` and `FromAddress` make the settings: host, port, user, password, database, TLS and how long to wait.
- `Open` gives a client. It connects at the first command, and again when the connection was lost. Any number of tasks may
  use it at once through clones of its `Handle`, and what they ask at the same time goes out together.
- `Get`, `Set`, `SetFor`, `Delete` and `Increase` cover the usual things. `Of` builds every other command, and `Do` sends it.
- `Batch` sends several commands at once. `Together` does the same in a transaction, so that all happen or none.
- `Subscribe` listens to channels and patterns over a connection of its own. After a lost connection it subscribes again
  and says so with `Gap`, because messages in between are gone.
- A `Value` holds an answer: nothing, a bool, a number, bytes, a list, a map or an error.

A command whose connection ends before the answer gives an error and is not sent again, for the server may have done it.
Commands that wait on the server, such as `BLPOP`, need `Waiting` and a client of their own.

## Use

```
dependency redis ^0.1.0 registry foundation
```

```foundation
import redis

task visit($handle redis.Handle, $page String) Result<i64, String> {
    const counting = handle.Increase("visits:" + page, 1)
    const counted = $counting.wait()
    const count = counted else reason {
        return .Err(redis.Reason(reason))
    }
    const command = redis.Of("ZADD").Text("pages").Integer(count).Text(page)
    const adding = handle.Do($command)
    const added = $adding.wait()
    match added {
        Ok(value): .Ok(count)
        Err(reason): .Err(redis.Reason(reason))
    }
}

fn main() i32 {
    const config = redis.FromAddress("redis://localhost") else {
        return 1
    }
    const client = redis.Open($config)
    const visiting = spawn visit(client.Handle.Clone(), "home")
    match $visiting.wait() {
        Ok(count): 0
        Err(reason): {
            print(reason)
            1
        }
    }
}
```

The client speaks RESP3 and falls back to RESP2 for servers before version 6. The tests follow scripts with the bytes of
such servers. It was also run against Redis 7.0.

## License

MIT OR Apache-2.0.
