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
| Billboard 200™ | [`data/billboard-200.parquet`](data/billboard-200.parquet) | 1963-01-05 | 2026-09-19 | 649,530 | 9.2 MB | `b0e8bac131262e5bd052f11dd58959f08cd2606b4d0009b1d2be1ad9129695ae` |
| Country Airplay | [`data/country-airplay.parquet`](data/country-airplay.parquet) | 2012-01-21 | 2026-09-19 | 45,900 | 576.9 KB | `016514a9532f8dc73ae9a76d35e8bfe8f71c5f65f2bd63fe0472501180bc160c` |
| Hot Dance/Electronic Songs | [`data/dance-electronic-songs.parquet`](data/dance-electronic-songs.parquet) | 2013-08-10 | 2026-09-19 | 32,051 | 522.2 KB | `b4feff002bfd8337902b7d33837dd396fe093be37a6aa24be2847d7c761d90fc` |
| Billboard Hot 100™ | [`data/hot-100.parquet`](data/hot-100.parquet) | 1958-08-09 | 2026-09-19 | 355,491 | 5.0 MB | `401a1b241d63d069935fbb6ed26d367f4537fd69ffe4cd60a7389b05aa17afc7` |
| Mainstream Rock Airplay | [`data/hot-mainstream-rock-tracks.parquet`](data/hot-mainstream-rock-tracks.parquet) | 1981-03-21 | 2026-09-19 | 94,960 | 1.2 MB | `9c402a67d07d8e7be89b9520886c8d3b5060b6931ba7b58d9e5d9cb2a8ad9ab0` |
| Pop Airplay | [`data/pop-songs.parquet`](data/pop-songs.parquet) | 1992-03-21 | 2026-09-19 | 72,040 | 1008.1 KB | `61b56284d6f963d7a9544d7b9080dc97e42d7b174c532f8c9ac14f40ed6bb132` |
| Hot R&B/Hip-Hop Songs | [`data/r-b-hip-hop-songs.parquet`](data/r-b-hip-hop-songs.parquet) | 1958-10-25 | 2026-09-19 | 254,426 | 3.5 MB | `d0b8e7e3936790c2ad53cec041b08af94d510233c6de6a4aaba2d88545274d3c` |
| Hot Rock & Alternative Songs | [`data/rock-songs.parquet`](data/rock-songs.parquet) | 2009-07-18 | 2026-09-19 | 44,852 | 670.0 KB | `331a9a317cb591070ce54c23235182ddd2e4477295c6991ae1f9f437c66a554c` |
