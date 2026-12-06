# Billboard Charts Archive

A weekly-updated archive of historical Billboard chart data, exported as one
[Apache Parquet](https://parquet.apache.org/) file per chart under `data/`.

The data is collected by `billboard_charts_archive.py` and refreshed every
Sunday by the [`weekly-update`](.github/workflows/weekly-update.yml) GitHub
Actions workflow.

## Chart inventory

This section is generated from the parquet files on every update; the table lists each chart, its file, the date range it covers, and the SHA-256 of the file.

| Chart | File | From | To | Rows | Size | SHA-256 |
| ----- | ---- | ---- | -- | ----:| ----:| ------- |
| Adult Contemporary | [`data/adult-contemporary.parquet`](data/adult-contemporary.parquet) | 1961-07-22 | 2026-09-19 | 124,388 | 1.7 MB | `07b28d8af2c61bbc54675261da249bfd6c799dcd4869ea2205c8fd9a9aac2252` |
| Alternative Airplay | [`data/alternative-airplay.parquet`](data/alternative-airplay.parquet) | 1988-09-10 | 2026-09-19 | 76,270 | 1.0 MB | `62656c634ce8eabe96f46be9213f6fa803eb0df089a82f27a7bcab0aae1c3433` |
| Billboard Artist 100 | [`data/artist-100.parquet`](data/artist-100.parquet) | 2014-07-19 | 2026-09-19 | 63,600 | 862.6 KB | `f9bb4aa78e0a478aa728c5c6d50da7fbc00de9cee34835ada2c0ca97e307c543` |
| Billboard 200™ | [`data/billboard-200.parquet`](data/billboard-200.parquet) | 1963-01-05 | 2026-09-19 | 649,530 | 9.2 MB | `d74b3b266b505c3fc7332dd1ff1b36062d58aeed45a640ce49d42647d6f3499a` |
| Country Airplay | [`data/country-airplay.parquet`](data/country-airplay.parquet) | 2012-01-21 | 2026-09-19 | 45,900 | 576.9 KB | `016514a9532f8dc73ae9a76d35e8bfe8f71c5f65f2bd63fe0472501180bc160c` |
| Hot Dance/Electronic Songs | [`data/dance-electronic-songs.parquet`](data/dance-electronic-songs.parquet) | 2013-08-10 | 2026-09-19 | 32,051 | 522.2 KB | `74013ad0e5f32283bdfe3b44f972211227aee16ee9433893b1035dd9e64c41eb` |
| Billboard Hot 100™ | [`data/hot-100.parquet`](data/hot-100.parquet) | 1958-08-09 | 2026-09-19 | 355,491 | 5.0 MB | `08db11754b5e94863949ab7075d103722151aff4ff258bc1b34e9a6cb6f7f5a3` |
| Mainstream Rock Airplay | [`data/hot-mainstream-rock-tracks.parquet`](data/hot-mainstream-rock-tracks.parquet) | 1981-03-21 | 2026-09-19 | 94,960 | 1.2 MB | `9c402a67d07d8e7be89b9520886c8d3b5060b6931ba7b58d9e5d9cb2a8ad9ab0` |
| Pop Airplay | [`data/pop-songs.parquet`](data/pop-songs.parquet) | 1992-03-21 | 2026-09-19 | 72,040 | 1008.1 KB | `61b56284d6f963d7a9544d7b9080dc97e42d7b174c532f8c9ac14f40ed6bb132` |
| Hot R&B/Hip-Hop Songs | [`data/r-b-hip-hop-songs.parquet`](data/r-b-hip-hop-songs.parquet) | 1958-10-25 | 2026-09-19 | 254,426 | 3.5 MB | `466ec94aef8536ceb701d227a023732811426ac9a335bb7ca90601ea8bf3f499` |
| Hot Rock & Alternative Songs | [`data/rock-songs.parquet`](data/rock-songs.parquet) | 2009-07-18 | 2026-09-19 | 44,852 | 670.0 KB | `1300d5340acf168407b86d49adb52f60986aabb5c98754a2fde3ab5e78f6f9fb` |
