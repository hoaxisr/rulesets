# Geo-Aggregator

[Ground-Zerro/Geo-Aggregator](https://github.com/Ground-Zerro/Geo-Aggregator) (GPL-3.0) publishes
plain-text GeoSite and GeoIP lists together. FIRC subscribes directly to the upstream files.
The generated catalog contains names and URL templates.

Upstream stores each tag under `source/<first character, lowercased>/<tag>.txt` on `main`.
FIRC substitutes the tag into one `{}` per URL, so each upstream directory has its own source
(`geo-aggregator-a`, `geo-aggregator-1`, etc.). All sources share one GitHub Trees API lookup.
New tags in these directories appear on the next catalog build. If upstream adds a first-character
directory, add a corresponding source declaration.

The catalog includes every eligible published tag, including country GeoIP lists, broad categories
and files that mix domains with IPv4/IPv6 ranges. It uses FIRC's existing name validation and
skips empty files and files over the 8 MiB download limit. A mixed file is one subscription.
