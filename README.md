# excel

GridCraft for Goal Seek.

A browser spreadsheet for HCHS Mathematics: https://hchsmathematics.github.io/excel/

This is a build of [GridCraft](https://github.com/storytold/gridcraft) by the ArtCraft team, licensed
MIT OR Apache-2.0 (see `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`, `ATTRIBUTION.md`).
It is not an official ArtCraft build, and is not affiliated with Microsoft.

Everything the app needs to run is in this repository; it loads nothing from the GridCraft or ArtCraft sites.
Workbooks stay in the browser: Open reads a file from your computer and Save downloads it.

Try a sample: add `?sample=sales`, `?sample=budget` or `?sample=grades` to the address.

## Rebuilding

Built from upstream commit `0c0490b28ffa4d5755fe4a50892eae231bf97e2a` with Rust 1.97.0, Trunk 0.22.3,
wasm-bindgen 0.2.129 and wasm-opt 121. `hchs-changes.patch` holds our source changes (About box, page title and icon).

```sh
git clone https://github.com/storytold/gridcraft && cd gridcraft
git checkout 0c0490b28ffa4d5755fe4a50892eae231bf97e2a
git apply /path/to/hchs-changes.patch
rustup target add wasm32-unknown-unknown && cargo install trunk
cd apps/gridcraft-web && trunk build --release   # output in dist/web
```

Copy the contents of `dist/web` over the files here and push.
