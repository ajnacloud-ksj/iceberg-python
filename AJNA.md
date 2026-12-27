# Ajna build of pyiceberg

Branch `ajna/0.10.0` = upstream tag `pyiceberg-0.10.0` plus these upstream commits, cherry-picked
with `-x`, and nothing of our own under `pyiceberg/` except the version string:

| Upstream | What |
|---|---|
| apache/iceberg-python#4302 (`c97d6fc6`) | `Transaction.table_metadata` returns the table's metadata when nothing is staged |
| apache/iceberg-python#4303 (`8d1aa150`) | `update_table_metadata` copies the containers and shares the frozen models, no deep copy |

Why: on 0.10.0 every read of `Transaction.table_metadata` deep-copies the whole table metadata
(24 times per append), so commit time grows with the number of snapshots
(apache/iceberg-python#4294; ajnacloud-ksj/ibex-query-engine-lib#217, #218).

Rules
1. Only upstream commits go in. A change upstream lacks is sent upstream first.
2. A release is a tag `ajna-<version>`; `.github/workflows/ajna-release.yml` builds the source
   package and attaches it with its SHA-256. Consumers pin the file by URL and hash.
3. Exit: when the consumers move to an upstream release that holds both commits, they pin the
   upstream package again and this branch is archived.
