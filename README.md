# NOCFort Homebrew tap

Homebrew packages for [Pansophical](https://github.com/nocfort-hq/pansophical), the open-source AI agent recorder, and its standalone verifier `nocfort-adr`.

```sh
brew install nocfort-hq/tap/pansophical
```

This installs both `pansophical` and `nocfort-adr` on macOS and Linux (Intel and Arm).

## How this repository is updated

Nothing here is edited by hand. Each Pansophical release (GoReleaser, in the `release` workflow of nocfort-hq/pansophical) writes `Casks/pansophical.rb` with the new version and the SHA-256 of each archive. Homebrew checks every download against those checksums. To pull a bad release, revert its commit here by pull request.

The release files themselves are signed with cosign and carry build provenance; see [Install](https://github.com/nocfort-hq/pansophical/blob/main/docs/install.md) to check a download by hand.

## Licence

Apache-2.0, like Pansophical.
