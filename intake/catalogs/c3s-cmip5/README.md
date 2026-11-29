# C3S-CMIP5 Intake catalogs

## Version v20240711_v2

This release enriches the 2024-07-11 catalog with file sizes in bytes and
`mip_era=CMIP5`. All 171,687 rows, their order, and other metadata are unchanged.
The total logical file size is 41,322,042,836,604 bytes (41.32 TB).

Source: `c3s-data-pool update-catalog`, run against
`/work/ik1017/C3SCMIP5/data/c3s-cmip5` on Levante. The scan completed on
2026-11-28 at 19:57:04 CET, with no missing files or errors. Its output was
`/home/k/k204199/c3s-data-pool/catalogs/c3s-cmip5_v20240711_v2.csv.gz`.
The combined catalog is a byte-for-byte copy of that output; its SHA-256 is
`a1adf95ae33d6dca48c0405708ba58ea067410d209c8c2c0b9be379612ae712c`.

`../c3s.yaml` points to this release for the combined `c3s-cmip5` catalog,
which is used by `c3s-data-pool`. The four specialized CDS catalogs retain
version `v20240711`: their CDS metadata does not require this file-size update.
Previous catalog versions remain available.
