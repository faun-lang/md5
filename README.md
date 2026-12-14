# md5

MD5 for [Faun](https://github.com/faun-lang/faun), as RFC 1321 writes it:
the 16-byte digest of a message, computed in one call or a piece at a time.

```ruby
import md5 {Md5, md5_hash}

expect Str.hex(md5_hash("abc".to_utf8())) == "900150983cd24fb0d6963f7d28e17f72"
expect Md5.empty.update("ab".to_utf8()).update("c".to_utf8()).digest() == md5_hash("abc".to_utf8())
```

Use MD5 only for compatibility with formats that require it. It cannot
protect against tampering. For a modern digest use
[sha256](https://github.com/faun-lang/sha256); a digest alone does not
authenticate a message.

The API and its `expect` examples are in [`src/md5.fn`](src/md5.fn).
[`examples/basic.fn`](examples/basic.fn) hashes standard input.

## Using it

Each [release](https://github.com/faun-lang/md5/releases)'s notes give the
line to add to your package's `uses`.

## Releasing

Push a version tag. The release workflow tests the library, bundles it,
and publishes the bundle on the tag's release.

Versions follow semver as Faun reads it for 0.x: a breaking change bumps
the minor version, anything else (a new function, a fix, a documentation
change) the patch version. Agents tag patch releases themselves when a merge
changes what users see; the minor version and 1.0 are the owner's decision.

## License

[Zero-Clause BSD](LICENSE).
