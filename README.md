# HeadMania spectrum styles

New Play-tab spectrum styles for [HeadMania.org UpSampler](https://upsampler.headmania.org) on Windows and macOS. The app
downloads them only when you click **Settings › Performance › Spectrum › Look for new styles**. Nothing is fetched in the
background, and nothing about you is sent.

How the files work:
- `latest.json` tells the app which pack to fetch.
- Each `spectrum-v<N>.pack` is signed (`spectrum-v<N>.sig`) with a key used for nothing else.
- The app checks the signature before it uses a pack, and again every time it loads one.
- A pack only draws pictures, inside a sandbox: it cannot reach the app, your files or the network.
- iPhone and iPad get new styles with App Store updates instead.

This repository holds published style packs only. The app and its source live elsewhere; app releases are at
[HeadManiaReleases](https://github.com/danghe/HeadManiaReleases).
