# C3S-CORDEX Intake catalogs

## Version v20260107_v3

This release enriches the 2026-01-07 catalog with file sizes in bytes and
`mip_era=CORDEX`, after the missing data was filled on Levante. All 568,405 rows
have positive integer sizes. Their order and all other metadata are unchanged
from the original catalog. The total reported logical file size is
249,652,237,141,887 bytes (249.65 TB).

Source: the updated catalog on Levante at
`/home/k/k204199/c3s-data-pool/catalogs/c3s-cordex_v20260107_v3.csv.gz`,
copied on 2026-12-01. The catalog is a byte-for-byte copy of that output;
its SHA-256, verified against the source, is
`7887cc659582087f29a936f03758cb5383dbc26c1bd38b6835796cfee7146ed4`.

`../c3s.yaml` points to this release for the `c3s-cordex` catalog,
which is used by `c3s-data-pool`. Earlier catalog versions remain available,
except for the unused v20260107_v2 intermediate catalog, which was removed.
