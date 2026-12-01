# Changelog

## 1.2.0 (2026-12-01)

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
