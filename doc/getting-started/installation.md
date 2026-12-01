# Installation

```bash
npm install aas-package3-typescript
```

## Migrating from 1.1.0 and Earlier

`PackageReadWrite.Close()` now flushes the package if it has been modified since
it was opened or last flushed. Up to 1.1.0, `Close()` did not flush, so unflushed
changes were dropped. If you call `Close()` in a `finally` block, an exception
now writes a half-done modification.

Use `WithPackage` instead, or call `Discard()` on the error path.

Old pattern:

```ts
const pkg = await packaging.OpenReadWrite(path);
try {
    // ... modify pkg ...
    await pkg.Flush();
} finally {
    pkg.Close();
}
```

New pattern:

```ts
await WithPackage(packaging.OpenReadWrite(path), async (pkg) => {
    // ... modify pkg ...
});
```

Further changes:

* If you relied on `Close()` to drop in-memory changes, call `Discard()` instead.
* After `Close()` or `Discard()`, the package and its parts throw
  `ErrPackageClosed`. Read all the data you need before closing.
* On a stream whose `writeAll` returns a Promise, `Close()` of a modified package
  throws. Use `CloseAsync()` instead.

See [Read / Write](read-write.md) for details.
