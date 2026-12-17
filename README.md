# md5

MD5 for [Faun](https://github.com/faun-lang/faun), as RFC 1321 writes it:
the 16-byte digest of a message, computed in one call or a piece at a time.

```ruby
import md5 {Md5, md5_hash}

# The digest of a whole message, shown as hex.
expect Str.hex(md5_hash("abc".to_utf8())) == "900150983cd24fb0d6963f7d28e17f72"

# The same digest, given the message a piece at a time.
expect Md5.empty.update("ab".to_utf8()).update("c".to_utf8()).digest() ==
  md5_hash("abc".to_utf8())
```

Use MD5 only for compatibility with formats that require it. It cannot
protect against tampering. For a modern digest use
[sha256](https://github.com/faun-lang/sha256); a digest alone does not
authenticate a message.

The API and its examples are in [`src/md5.fn`](src/md5.fn), and on
[the documentation site](https://faun-lang.github.io/md5/).
[`examples/basic.fn`](examples/basic.fn) prints the MD5 of standard input,
and [`examples/stream.fn`](examples/stream.fn) does it 64 KiB at a time, for
input of any size:

```sh
printf abc | faun run examples/basic.fn
faun run examples/stream.fn < big.iso
```

## How to add to your project

Each [release](https://github.com/faun-lang/md5/releases)'s notes give the
line to add to your package's `uses`.

## Releasing

Push a version tag. The release workflow tests the library, bundles it,
publishes the bundle on the tag's release, and publishes the documentation
that `faun docs` writes to GitHub Pages.

Versions follow semver as Faun reads it for 0.x: a breaking change bumps
the minor version, anything else (a new function, a fix, a documentation
change) the patch version. Agents tag patch releases themselves when a merge
changes what users see; the minor version and 1.0 are the owner's decision.
