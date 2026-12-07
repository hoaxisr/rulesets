# Rule-set catalog sources

FIRC searches this catalog when a list is added to a group. The catalog lists names only. A router
downloads just the lists its owner picks, straight from their URLs, and refreshes them on the list's
interval like any other subscription.

## Files

- `catalog.json` — what every router fetches:
  - the built-in sources, `sagernet` and `hoaxisr`;
  - `providers`, the id and display name of every provider.

  FIRC versions that predate `providers` ignore it and see the same catalog as before.
- `catalog/<provider>.json` — one optional provider's sources, in the same format (`generated`, `sources`).
  - The WebUI asks for it when the owner has enabled the provider and searches for a preset.
  - Every source id in it is the provider id, or the provider id and a dash (`itdog-services`).

| id | What | URL template | Names from |
|---|---|---|---|
| `sagernet` | GeoSite: v2fly domain-list-community compiled by SagerNet/sing-geosite | `SagerNet/sing-geosite/rule-set/geosite-{}.srs` | that branch |
| `hoaxisr` | this repository's own rule-sets | `hoaxisr/rulesets/master/srs/{}.srs` | `srs/` |

All templates start with `https://raw.githubusercontent.com/`. A name in two sources is two separate
lists; the WebUI tells them apart by the source id badge.

## Adding a provider

Add `scripts/providers/<id>.json`, plus `scripts/providers/<id>.md` with its notes and license.

FIRC routes by domain, so a provider brings domain lists, plus IP lists only for one service each (a
messenger's or a game's own prefixes, for UDP to addresses known in advance). Country GeoIP and wide IP
lists (`ru`, `us`, `ru-blocked`, a CDN's whole range) are outside that policy.
The optional [Geo-Aggregator provider](scripts/providers/geo-aggregator.md) follows its
upstream catalog and includes all published GeoSite and GeoIP tags within FIRC's limits.

```json
{
  "name": "Display name",
  "sources": [
    {
      "id": "<id>-services",
      "url": "https://raw.githubusercontent.com/<owner>/<repo>/<ref>/services/{}.lst",
      "tree": "<owner>/<repo>@<ref>",
      "path": "services/([a-z0-9_-]+)\\.lst",
      "floor": 8,
      "examples": {"services/discord.lst": "discord", "srs/discord.srs": null}
    }
  ]
}
```

The index supports up to 64 providers including the two built-ins. Display names take 1–32 printable UTF-8 bytes.

Each field of a source:
- `tree` is listed through one GitHub Trees API call.
- `path` captures the name from each file path.
- `floor` is the fewest names a listing may have before it is taken for a broken one.
- `examples` are paths the pattern must turn into those names (or skip, for `null`); the tests check them.

A file the router could not fetch (empty, or over FIRC's 8 MiB list cap) is left out. Nothing else is
needed: `build_catalog.py` picks the file up and writes `catalog/<id>.json`.

## Updates and failures

`Build rule-set catalog` (`catalog.yml`) lists every source again, daily and after the workflows that
change rule-sets.
- A source that cannot be listed, or comes back with fewer names than its floor, keeps its previous names. Other sources and providers are not affected.
- If a built-in source is unavailable and has no previous listing to reuse, publication is skipped.
- A provider with no source at all is left out of `providers` and gets no file. The rest is still
  published, and the run then fails, so a provider that never listed does not vanish behind a green run.
- Provider files are written before `catalog.json`, in the same commit.
- A catalog over 512 KiB (FIRC's cap per optional provider) is not written, and the previous files stay.

A tag that upstream deletes disappears from the catalog. A router subscribed to it keeps its last rules
and reports the failed refresh.

## Licenses

- v2fly/domain-list-community (behind `sagernet`) — MIT.
- Each optional provider's license and attribution are in `scripts/providers/<id>.md`.
