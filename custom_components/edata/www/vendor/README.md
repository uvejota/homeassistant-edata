# Vendored frontend libraries

Served by Home Assistant next to `edata-card.js` (browser-cached for a month),
so the card loads without reaching external CDNs. Keep the version in the file
name: a new version gets a new URL and is never served stale from the cache.

| File | Source | License |
| --- | --- | --- |
| `lit-core-3.3.3.min.js` | https://cdn.jsdelivr.net/gh/lit/dist@3.3.3/core/lit-core.min.js | BSD-3-Clause (Google LLC) |
| `apexcharts-5.3.3.esm.js` | https://registry.npmjs.org/apexcharts/-/apexcharts-5.3.3.tgz (`dist/apexcharts.esm.js`) | ApexCharts Community License (https://github.com/apexcharts/apexcharts.js/blob/main/LICENSE) |

ApexCharts is imported on demand, when a card draws its first chart, as an ES
module (not as a global `window.ApexCharts`)
and the card passes its options to every chart instead of using the global
`window.Apex` defaults, so it does not clash with other cards that ship their
own ApexCharts, such as apexcharts-card.
