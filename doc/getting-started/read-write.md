# Read / Write

Use `OpenReadWrite` or `Create` to mutate package parts.

The changes are kept in memory until they are flushed:

* `Flush()` writes the pending changes. Use it to save in the middle of a session.
  `FlushSync()` does the same synchronously.
* `Close()` flushes the package if it has been modified since it was opened or
  last flushed, and then closes it. A package opened read-write and closed
  without changes is left untouched.
* `Close()` is synchronous. If you opened the package on a stream whose
  `writeAll` returns a Promise, it can't wait for the write, so it throws and
  leaves the package open and modified. Use `CloseAsync()` for such streams.
  Note that the library only learns that the stream is asynchronous by calling
  `writeAll`, so the first such call has already started a write which is not
  confirmed. A following `Flush()` or `CloseAsync()` waits for it before
  writing again.
* `Discard()` closes the package without writing the pending changes. It is a
  no-op if the package has already been closed.
* Once a package is closed, its methods and the methods of its parts throw
  `ErrPackageClosed`. Read everything you need before closing.

`WithPackage` combines these like a `with` block: it closes (and thus flushes)
the package when the callback completes, but discards the changes when the
callback throws, so a half-done modification never reaches the disk.

```ts
import { NewPackaging, WithPackage } from 'aas-package3-typescript';

const packaging = NewPackaging();

await WithPackage(packaging.OpenReadWrite('/path/to/some/file.aasx'), async (pkg) => {
    const part = await pkg.PutPart(
        new URL('https://package.local/aasx/data.json'),
        'application/json',
        new TextEncoder().encode('{}')
    );
    await pkg.MakeSpec(part);
});
```

If you can not use `WithPackage`, discard the package on the error path and close
it at the end:

```ts
const pkg = await packaging.OpenReadWrite('/path/to/some/file.aasx');
try {
    // ... modify the package ...
    pkg.Close();
} finally {
    pkg.Discard(); // no-op after a successful Close
}
```

Do not call `Close()` in a `finally` block of a modification, since it would
write a half-done modification when an error is thrown.

## Streams

When you create or open a package on a stream, `writeAll(data)` must replace the
whole content of the stream with `data`. If the stream holds more bytes than
`data`, the remaining bytes must be removed. Otherwise a package that shrank,
e.g., after deleting a part, leaves stale bytes behind and can not be opened
anymore.
