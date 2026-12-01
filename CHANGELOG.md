# Changelog

## 1.2.0 (2026-12-01)

* `Close()` now flushes a read-write package if it has been modified since it was opened or last flushed,
  following SQLite's commit semantics. Up to 1.1.0, unflushed changes were dropped. An unmodified package
  is left untouched. See [Migrating from 1.1.0 and earlier](doc/getting-started/installation.md#migrating-from-110-and-earlier),
  since `Close()` in a `finally` block now writes a half-done modification when an error is thrown (#120)
* Add `WithPackage`, which closes and thus flushes a package when its body completes, and discards the changes
  when the body or the final flush throws (#120)
* Add `CloseAsync()` and `FlushSync()`, and `Discard()` to close a read-write package without writing (#120)
* Throw `ErrPackageClosed` when a closed package or its parts are used (#120)
* Add SECURITY.md and NOTICE.md, and complete the package metadata (`author`, `bugs` and `homepage`) (#129)
* Add REUSE-compliant copyright and license headers (#111)
* Add this changelog and ship it with the package

## 1.1.0 (2026-10-16)

* Add `PackageRead.Parts()`, which lists all parts in a package, including parts that no relationship targets (#96)
* Match part names case-insensitively and regardless of percent-encoding, as ISO/IEC 29500-2 requires,
  in `FindPart`, `MustPart`, `DeletePart`, `IsSpec` and the relationship accessors (#97)
* Read packages whose ZIP entry names contain a literal space or a stray `%`, `?` or `#` (#97)
* Write parts read from an existing package back under their original ZIP entry name,
  and keep the case of the source part in the names of relationship files (#97)
* Move the repository to the Eclipse AAS Core Works project
  (https://github.com/eclipse-aascw/aas-package3-typescript), and update the package metadata and links (#98)

## 1.0.0 (2026-06-07)

* First stable release on npm
* Derive the package version from the release tag when publishing

## 1.0.0-rc.2 (2026-05-08)

* Depend on xmlsax-typescript 1.0.0-rc.2

## 1.0.0-rc.1 (2026-04-30)

* Initial version: read and write AASX packages from files, streams and bytes, in Node.js and in the browser
