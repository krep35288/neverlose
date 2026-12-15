# neverlo9selua

Modified NeverLose CS2 loader and DLL build with third-party ad banner removed and updated links.

## Downloads

Grab the latest release from [Releases](https://github.com/krep35288/neverlose/releases/tag/Release):

- `neverlosecs2.exe` — loader (`v3.7.5.61`)
- `neverlosecs2.dll` — cheat DLL
- `release.json` — release manifest

## Changes

- Completely removed the `spurdoverse.app` ad banner (menu render hook, texture preloader, embedded image data, and strings).
- Replaced the `Report an Issue` link with `https://noasaservice.lol/api/get`.
- Updated Lua API documentation URLs to `https://github.com/krep35288/neverlo9selua`.
- Pointed `neverlosecs2.exe` directly to `https://github.com/krep35288/neverlo9selua/releases/latest/download/release.json`.
- Updated the loader's expected DLL hash and cached filename (`NLRelease-a56b6d3aba0c.dll`) to match the modified DLL.

## Checksums (SHA-256)

| File | SHA-256 |
|---|---|
| `neverlosecs2.exe` | `8256500b07e69dd5d380450765cf8ffc3252094a092fa1cce8b575eeb2419890` |
| `neverlosecs2.dll` | `a56b6d3aba0c5f7ba998eb2dcbd66527b7efef7916900f1714637fa85f773fe4` |

## Documentation

- [Lua API Documentation](https://github.com/krep35288/neverlo9selua/blob/main/docs/compatibility.md)
