> **This repository is archived.** Its code moved, with history, to [Tolmon/porthmos-node](https://github.com/Tolmon/porthmos-node) under `crates/`. Versions tagged here still build.

# porthmos-update

`porthmos-update` is a library for self-update from a signed release manifest; [its README](porthmos-update/README.md) shows how to use it. `porthmos-release` is the tool [Porthmos](https://github.com/Tolmon/porthmos) packages, signs and verifies its releases with; it holds the key those releases are trusted by. `porthmos-update` depends on no Porthmos crate; `porthmos-release` depends on `porthmos-update` only.

## The manifest

A release is announced by `latest.json`, signed in `latest.json.sig`. Besides the version and the artifacts it names its `product`, its `channel` and the time it `expires`. The updater refuses a manifest made for another product or channel, or one that has expired, so a feed has to be published again before then. `porthmos-release manifest` takes the channel from the version and sets the expiry 365 days after `--released`; `--valid-days` changes that.

## Use

Depend on the library by tag:

```toml
porthmos-update = { git = "https://github.com/Tolmon/porthmos-update", tag = "v0.3.2" }
```

Install the release tool from the same tag:

```sh
cargo install --locked --git https://github.com/Tolmon/porthmos-update --tag v0.3.2 porthmos-release
```

To work on it together with the desktop, run `scripts/link-update.sh <path-to-this-checkout>` in the desktop repository.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option. Versions released earlier under MIT alone stay MIT; the dual licence covers new versions.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
