# My Live TV — USA + Jordan/MENA

Static Stremio addon (no server required) serving liveness-verified IPTV channels.

**Install:**
```
https://raw.githubusercontent.com/Malkawi98/my-live-tv/main/manifest.json
```

Sources merged: [iptv-org](https://github.com/iptv-org/iptv) `countries/us`, `countries/jo`,
`regions/arab`, plus Sports/Gulf groups from a community playlist.

Every stream URL was probed (browser UA + Referer, 14s timeout) and only channels
returning a valid HLS manifest were kept. Adult content excluded.

Layout follows the static-addon pattern:
```
manifest.json
catalog/tv/all.json
catalog/tv/all/genre={Genre}.json
meta/tv/{id}.json
stream/tv/{id}.json
```

Streams rot over time — rebuild periodically to drop dead channels.
