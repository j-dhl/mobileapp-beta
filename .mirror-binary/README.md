# Binary and oversized files

Files that are binary or larger than the mirror request limit are stored here as base64 parts.
Run restore-binaries.sh on a clone to rebuild them at their original paths.

## `package-lock.json`

`package-lock.json` is not binary, but at 217,478 bytes it is far past the request
limit for a single file write, so it is kept here as gzip-compressed base64 parts.
Unlike the `docs/*.png` parts in this directory, these parts are **gzipped** before
being base64-encoded.

| | |
| --- | --- |
| Upstream path | `package-lock.json` |
| Size | 217,478 bytes |
| Upstream blob (git) | `2fdb17ff8a2cd5b869c488aaeb4dfef3d5cf3c40` |
| SHA-1 of contents | `20efb444ad13fc360bebbc81c6a1bcfaf5294251` |

Reconstruct, from this directory:

```sh
cat package-lock.json.b64.gz.part* | base64 -d | gunzip -c > package-lock.json
```

Verify the result:

```sh
wc -c package-lock.json                # 217478
sha1sum package-lock.json              # 20efb444ad13fc360bebbc81c6a1bcfaf5294251
git hash-object package-lock.json      # 2fdb17ff8a2cd5b869c488aaeb4dfef3d5cf3c40
```

Moving the reconstructed file to `package-lock.json` at the repository root
reproduces the upstream `main` tree. Every other file in this repository is at
its upstream path.

### Parts

Concatenate in lexical order (`part00` … `part15`), 3,782 base64 characters each
(the last is 3,786), 60,516 characters — 45,386 bytes of gzip stream in total.

| Part | Bytes | Git blob |
| --- | --- | --- |
| `package-lock.json.b64.gz.part00` | 3,782 | `f44f3253204dee82d0b2e1d44cf8fae611818f9f` |
| `package-lock.json.b64.gz.part01` | 3,782 | `1564d3575bc59afdbcb6169e87542e58877379f3` |
| `package-lock.json.b64.gz.part02` | 3,782 | `514db60bac4bb615dd9f181d64d7b907df2cb2ca` |
| `package-lock.json.b64.gz.part03` | 3,782 | `a7e69dca05793c147d22ec48eeccd8cd9235e3ad` |
| `package-lock.json.b64.gz.part04` | 3,782 | `1c3c27eb4a5f6d3971fd3ad6405d3ee00fbc7d85` |
| `package-lock.json.b64.gz.part05` | 3,782 | `b8c9a1a5dda6a4cd04c1badb197d8a1c4b8fc19b` |
| `package-lock.json.b64.gz.part06` | 3,782 | `521e651d51eebffd7778c05c8f686619bc5f0efc` |
| `package-lock.json.b64.gz.part07` | 3,782 | `13a6aa9ea7894103501601988caa177ec734282d` |
| `package-lock.json.b64.gz.part08` | 3,782 | `d1a1fd4e0e584ef6d424d2a807e6c5141a74db41` |
| `package-lock.json.b64.gz.part09` | 3,782 | `33a1a3691a71d4a89ecf7c9e611b120b628764e4` |
| `package-lock.json.b64.gz.part10` | 3,782 | `1fcd579922ea3ebd1082f343082497a56378bd76` |
| `package-lock.json.b64.gz.part11` | 3,782 | `9fd6d303f4157881251e9ece09cae9224601d72d` |
| `package-lock.json.b64.gz.part12` | 3,782 | `5b6181cecb24dadc443b005219158f5c6cdd3244` |
| `package-lock.json.b64.gz.part13` | 3,782 | `d95271155b5977f03ca61918791886e107e41769` |
| `package-lock.json.b64.gz.part14` | 3,782 | `2de73c9a05f1da52cb7d5b7bde1f2a79a032ddc9` |
| `package-lock.json.b64.gz.part15` | 3,786 | `65c709ca1fd89b4bbba4121332b40c73d1267de1` |
