# neverlose
Modified NeverLose CS2 loader &amp; DLL build — ad banner removed, updated endpoints and Lua API docs.

## Downloads
Grab the latest release from [Releases](https://github.com/krep35288/neverlo9selua/releases/latest):
- `neverlosecs2.exe` — loader (`v3.7.5.61`)
- `neverlosecs2.dll` — payload DLL
- `release.json` — release manifest for the loader
## Changes
- Completely removed the `spurdoverse.app` ad banner (render hook, texture preloader, embedded image data, and strings).
- Replaced the `Report an Issue` link with `https://noasaservice.lol/api/get`.
- Updated the Lua API documentation URL to `https://github.com/krep35288/neverlo9selua`.
- Updated `neverlosecs2.exe` payload hash and cached DLL naming (`NLRelease-a56b6d3aba0c.dll`) to match the modified DLL.
## Checksums (SHA-256)
| File | SHA-256 |
|---|---|
| `neverlosecs2.exe` | `0d71227070b0b10f480b4ed35f204db9beccebf2527e935df6de49a212ab6035` |
| `neverlosecs2.dll` | `a56b6d3aba0c5f7ba998eb2dcbd66527b7efef7916900f1714637fa85f773fe4` |
## Custom `release.json` source
If you want `neverlosecs2.exe` to pull `release.json` from this repository, place `payload-source.json` next to `neverlosecs2.exe`:
```json
{
  "manifest_url": "https://github.com/krep35288/neverlo9selua/releases/latest/download/release.json"
}
```
## Documentation
- [Lua API Documentation](https://github.com/krep35288/neverlo9selua/blob/main/docs/compatibility.md)
