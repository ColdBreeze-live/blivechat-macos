# BLiveChat macOS integration

A macOS-oriented BLiveChat source snapshot and integration layer for the Bilibili OBS live stack.

This is based on the upstream [BLiveChat](https://github.com/xfgryujk/blivechat) project and is intended for macOS local use. Windows compatibility is not guaranteed.

## Included

- BLiveChat backend and frontend source
- custom public danmaku template under `custom/`
- macOS-oriented local integration notes

## Local setup

Install the Python dependencies with `uv`, copy `data/config.example.ini` to a local `config.ini`, and keep credentials and room identity outside Git. Install the custom template and plugins into the local BLiveChat data directory.

This repository does not contain a live-room key, stream key, database, or runtime logs.

## Related components

- [`blivechat-say-macos`](https://github.com/ColdBreeze-live/blivechat-say-macos)
- [`blivechat-history-plugin`](https://github.com/ColdBreeze-live/blivechat-history-plugin)
- [`splayer-point-song-plugin`](https://github.com/ColdBreeze-live/splayer-point-song-plugin)
- [`splayer-lyrics-browser`](https://github.com/ColdBreeze-live/splayer-lyrics-browser)

## License

The upstream license is preserved in `LICENSE`. Custom integration files are MIT-licensed unless an upstream file states otherwise.
