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
| Adult Contemporary | [`data/adult-contemporary.parquet`](data/adult-contemporary.parquet) | 1961-07-22 | 2026-09-19 | 124,388 | 1.7 MB | `7fe85b7ffbecf772ff5fcb10a4d87b12a21ff4eed6e093f201e3176ad800dcd6` |
| Alternative Airplay | [`data/alternative-airplay.parquet`](data/alternative-airplay.parquet) | 1988-09-10 | 2026-09-19 | 76,270 | 1.0 MB | `777267d26fa5768290e6dc505a0479657f207cb55e1efe906cb2dd9116c367ff` |
| Billboard Artist 100 | [`data/artist-100.parquet`](data/artist-100.parquet) | 2014-07-19 | 2026-09-19 | 63,600 | 862.6 KB | `50b0d397fe83b320c1f7535d3dd5a989399e0d9086f59d4fff1b185642d0c97c` |
| Billboard 200™ | [`data/billboard-200.parquet`](data/billboard-200.parquet) | 1963-01-05 | 2026-09-19 | 649,530 | 9.2 MB | `83a31714c6429c0503e9b42e06ec76bd52053476fe73ef960d5202f0e42e3705` |
| Country Airplay | [`data/country-airplay.parquet`](data/country-airplay.parquet) | 2012-01-21 | 2026-09-19 | 45,900 | 576.9 KB | `343dff61bce23a68aad4024c6198b3c41beed3008937fbe41eb967ba43185c39` |
| Hot Dance/Electronic Songs | [`data/dance-electronic-songs.parquet`](data/dance-electronic-songs.parquet) | 2013-08-10 | 2026-09-19 | 32,051 | 522.2 KB | `393641d6657198de89b8566012381d49efb1fcd4838c8c2dd44c6e27a1164ba8` |
| Billboard Hot 100™ | [`data/hot-100.parquet`](data/hot-100.parquet) | 1958-08-09 | 2026-09-19 | 355,491 | 5.0 MB | `080bb7dc2cbfba5143108e91f6c8da2c9c2b83a6446c9c509336bc77956f2434` |
| Mainstream Rock Airplay | [`data/hot-mainstream-rock-tracks.parquet`](data/hot-mainstream-rock-tracks.parquet) | 1981-03-21 | 2026-09-19 | 94,960 | 1.2 MB | `eb0988dfe966198ba0970fa5605a32dd672a3f9163a696fe1fb3fca98f0745a3` |
| Pop Airplay | [`data/pop-songs.parquet`](data/pop-songs.parquet) | 1992-03-21 | 2026-09-19 | 72,040 | 1008.1 KB | `e3b2d4b41536cb65de64c86a2efcf270125140610244b5caffd85898c673b898` |
| Hot R&B/Hip-Hop Songs | [`data/r-b-hip-hop-songs.parquet`](data/r-b-hip-hop-songs.parquet) | 1958-10-25 | 2026-09-19 | 254,426 | 3.5 MB | `58a3feba1fdd36d8d5aee11ff3b1804520a5f22203374996455e0d96d6537ef3` |
| Hot Rock & Alternative Songs | [`data/rock-songs.parquet`](data/rock-songs.parquet) | 2009-07-18 | 2026-09-19 | 44,852 | 669.9 KB | `261f37a344d4cc75e334013a24ec96e101e5200076dab6c52e6d2d2482428605` |
