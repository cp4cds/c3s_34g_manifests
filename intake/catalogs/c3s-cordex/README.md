# C3S-CORDEX Intake catalogs

## Version v20260107_v3

This release updates the four file sizes reported as zero in v2 after the
missing data was filled on Levante. All 568,405 rows now have positive integer
sizes. Their order, columns, and all metadata other than those four sizes are
unchanged from v2. The total reported logical file size is
249,652,237,141,887 bytes (249.65 TB).

Source: the updated catalog on Levante at
`/home/k/k204199/c3s-data-pool/catalogs/c3s-cordex_v20260107_v3.csv.gz`,
copied on 2026-12-01. The catalog is a byte-for-byte copy of that output;
its SHA-256, verified against the source, is
`7887cc659582087f29a936f03758cb5383dbc26c1bd38b6835796cfee7146ed4`.

`../c3s.yaml` points to this release for the `c3s-cordex` catalog,
which is used by `c3s-data-pool`. Previous catalog versions remain available.

## Version v20260107_v2

This release enriches the 2026-01-07 catalog with file sizes in bytes and
`mip_era=CORDEX`. All 568,405 rows, their order, and other metadata are unchanged.
The total reported logical file size is 249,648,259,090,257 bytes (249.65 TB).
All sizes are nonnegative integers; four rows report a size of zero.

Source: the updated catalog on Levante at
`/home/k/k204199/c3s-data-pool/catalogs/c3s-cordex_v20260107_v2.csv.gz`,
copied on 2026-11-29. The catalog is a byte-for-byte copy of that output;
its SHA-256 is
`9e1662486330b26902be4e929cb1d17a53c4fbbcc3e07a4546275e4c4f0223e5`.

This release was superseded by v20260107_v3.
