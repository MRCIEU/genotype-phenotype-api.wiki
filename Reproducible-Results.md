<html><head></head><body><h1>Reproducible Results</h1>
<p>The data behind the Genotype-Phenotype Map (GPMap) is updated over time as new studies are added and the pipeline improves. Each update is a new <strong>map version</strong>. Colocalisation group ids (<code>coloc_group_id</code>) and rare result ids are recalculated for every map version, so a script or paper that used them can only be reproduced against the same map version.</p>
<p>The website and public API always serve the latest map version. Older map versions aren't hosted, but their databases are kept in a public bucket, and <code>gpmap_local.sh</code> runs any of them on your own machine.</p>
<h2>What is versioned</h2>

Version | What it identifies | Where it comes from
-- | -- | --
Map version, e.g. 1.0.0 | The data: the studies included and every result derived from them | run_pipeline.sh -v <version> in genotype-phenotype-map, recorded in the gpmap_version table of studies.db
API version, e.g. 1.1.0 | The API code and response formats | VERSION in app/config.py. Docker images are tagged with it
Git SHA | The exact build of the API image | Set at build time in CI. Docker images are also tagged with it

</body></html># Reproducible Results

The data behind the Genotype-Phenotype Map (GPMap) is updated over time as new studies are added and the pipeline improves. Each update is a new **map version**. Colocalisation group ids (`coloc_group_id`) and rare result ids are recalculated for every map version, so a script or paper that used them can only be reproduced against the same map version.

The website and public API always serve the latest map version. Older map versions aren't hosted, but their databases are kept in a public bucket, and `gpmap_local.sh` runs any of them on your own machine.

## What is versioned

| Version | What it identifies | Where it comes from |
|---|---|---|
| **Map version**, e.g. `1.0.0` | The data: the studies included and every result derived from them | `run_pipeline.sh -v <version>` in [[genotype-phenotype-map](https://github.com/MRCIEU/genotype-phenotype-map)](https://github.com/MRCIEU/genotype-phenotype-map), recorded in the `gpmap_version` table of `studies.db` |
| **API version**, e.g. `1.1.0` | The API code and response formats | `VERSION` in `app/config.py`. Docker images are tagged with it |
| **Git SHA** | The exact build of the API image | Set at build time in CI. Docker images are also tagged with it |

Trait, study, variant and gene ids are carried over from one map version to the next where the same trait, study, variant or gene is still present. Coloc group ids and rare result ids, and the pleiotropy and pathway tables built from them, are not. If you need to refer to a result across map versions, use the trait, study and variant it belongs to.

## Record the versions behind your results

The API reports all three versions at [`[/v1/info/version](https://gpmap.opengwas.io/api/v1/info/version)`](https://gpmap.opengwas.io/api/v1/info/version):

```json
{"version": "1.1.0", "map_version": "1.0.0", "git_sha": "<git sha of the build>"}
```

From R (gpmapr 1.0.2 or later):

```r
gpmapr::gpmap_version()
```

From Python (gpmappy 1.0.2 or later):

```python
import gpmappy
gpmappy.gpmap_version()
```

gpmapr also prints the map version on the first request of each session (gpmappy logs it on the `gpmappy` logger at INFO level), so it shows up in R Markdown output and logs.

### Reporting in a paper

State the map version and the API version you used, and the package version if you used gpmapr or gpmappy. For example:

> Results were obtained from the Genotype-Phenotype Map (https://gpmap.opengwas.io), map version 1.0.0, API version 1.1.0, using gpmapr 1.0.2.

## Run an earlier map version locally

[`[scripts/gpmap_local.sh](https://github.com/MRCIEU/genotype-phenotype-api/blob/main/scripts/gpmap_local.sh)`](https://github.com/MRCIEU/genotype-phenotype-api/blob/main/scripts/gpmap_local.sh) downloads a map version's databases and starts the API, the website and Redis with Docker Compose.

### Requirements

* Docker, with the compose plugin (`docker compose version` should work), and curl.
* Disk space for the databases, which are several GB.
* Memory: each database connection can use up to 4 GB.
* The images are built for `linux/amd64`. On Apple Silicon Macs they run under emulation, which works but is slower.

### Quick start

The script works on its own, so you don't need to clone the repository:

```bash
curl -O https://raw.githubusercontent.com/MRCIEU/genotype-phenotype-api/main/scripts/gpmap_local.sh

# Which map versions can be downloaded
bash gpmap_local.sh --list

# Download map version 1.0.0 and run it with API version 1.1.0
bash gpmap_local.sh --map-version 1.0.0 --api-version 1.1.0
```

When it's ready, it prints:

* the website: http://localhost:8080
* the API docs: http://localhost:8000/docs
* the versions it's serving, from http://localhost:8000/v1/info/version

To stop it:

```bash
bash gpmap_local.sh --map-version 1.0.0 --down
```

Running it again for the same map version reuses the files it has already downloaded.

### Options

| Option | Meaning | Default |
|---|---|---|
| `--map-version V` | The map version to run (see `--list`) | Required |
| `--api-version T` | The API and website image tag. Use the API version you recorded with your results | `latest` |
| `--dir D` | Working directory. Each map version gets its own folder in it | `./gpmap_local` |
| `--data-dir P` | Use database files already on disk (`studies.db`, `coloc_pairs.db`, `associations.db`, `associations_full.db`, `ld.db`) instead of downloading them | |
| `--api-port N` | Port for the API | `8000` |
| `--web-port N` | Port for the website | `8080` |
| `--no-frontend` | Only run the API and Redis | |
| `--list` | List the map versions available to download | |
| `--down` | Stop and remove the containers of a map version | |

### What it does

1. Downloads `studies.db`, `coloc_pairs.db`, `associations.db`, `associations_full.db` and `ld.db` from `db/<map version>/` in the public `gp_map_public` bucket into `<dir>/<map version>/db/`. Interrupted downloads resume.
2. Writes a `docker-compose.yml`, an `nginx.conf` and an `.env` into `<dir>/<map version>/`.
3. Starts three containers: `mrcieu/genotype-phenotype-api:<api version>`, `mrcieu/genotype-phenotype-frontend:<api version>` and `redis:7-alpine`. It then waits for the API's `/health` endpoint to respond.

### Limitations

* GWAS uploads don't work in a local copy, because they need the upload worker and its data.
* Images are tagged with the API version only from builds made after version tags were added. For older API versions use `--api-version latest`, or the git SHA of the build.
* The website still loads its trait and variant SVG images from gpmap.opengwas.io.

## Point gpmapr or gpmappy at a local copy

Set the API URL and pin the map version. With the map version pinned, requests stop with an error if the API serves a different one, so an analysis can't silently run against the wrong data.

```r
options(gpmap_url = "http://localhost:8000", gpmap_map_version = "1.0.0")
```

```python
from gpmappy import GpmapClient
from gpmappy.config import GpmapConfig

client = GpmapClient(GpmapConfig(base_url="http://localhost:8000", map_version="1.0.0"))
```

The map version is checked on the first request of each session (or each `GpmapClient`). The pin also works against the public API: a script pinned to one map version stops at its first request once the live site has moved on to the next.

### Package versions

Each gpmapr and gpmappy release supports specific API versions, and stops with an "update gpmapr/gpmappy" error otherwise. To run against an older API version, install the package version you used originally:

```r
remotes::install_version("gpmapr", version = "1.0.2")
```

```bash
pip install gpmappy==1.0.2
```

## Query the databases directly

The databases are [[DuckDB](https://duckdb.org/)](https://duckdb.org) files, and the bucket is public. To skip the API, download them with the script, or by URL:

```
https://objectstorage.uk-london-1.oraclecloud.com/n/ieup4/b/gp_map_public/o/db/<map version>/<file>.db
```

DuckDB can also attach them over HTTPS without downloading, fetching only the parts a query needs:

```sql
INSTALL httpfs;
LOAD httpfs;
ATTACH 'https://objectstorage.uk-london-1.oraclecloud.com/n/ieup4/b/gp_map_public/o/db/1.0.0/studies.db'
  AS studies (READ_ONLY);
SELECT * FROM studies.gpmap_version;
```

Use a DuckDB version at least as new as the one that wrote the files. Newer DuckDB versions can read files written by older ones, but not the other way round.

## For maintainers: publishing a map version

1. Run the pipeline with a version: `./run_pipeline.sh -v <version>`. This writes `<version>` into the `gpmap_version` table of `studies.db`. A run without `-v` is recorded as `current`.
2. Sync the databases to the servers as usual: `Rscript sync_to_servers.R --db_files`. Then deploy with `update_data_update_code_restart.sh`.
3. Upload the databases to the public bucket: `Rscript sync_to_servers.R --db_bucket`. This reads the map version from `studies.db` and uploads the five served files to `db/<version>/` in `gp_map_public` (or `$ORACLE_PUBLIC_BUCKET_NAME`). It refuses to upload `current`, because `db/current/` would be overwritten by every run and couldn't be used to reproduce anything. The OCI user needs `OBJECT_CREATE` and `OBJECT_OVERWRITE` on the bucket.
4. Check the version is listed with `bash gpmap_local.sh --list`, and that the live API reports it at `/v1/info/version`.

Uploading the same map version again overwrites its files.

## Troubleshooting

| Error | Meaning | Fix |
|---|---|---|
| `The GPMap API at ... serves map version X, not Y` (gpmapr), or `MapVersionError` (gpmappy) | The API serves a different map version than the one you pinned | Run map version Y locally with `gpmap_local.sh`, or change the pin |
| `... serves map version (not reported), not Y` | The API build, or the database it serves, predates map versions | Use a newer API image (e.g. `--api-version latest`) with a map version from `--list` |
| `gpmapr X does not support version Y of the GPMap API` | The package and API versions don't match | Install the package version that supports that API version (see above) |
| `Could not download <file>.db for map version V` | The map version isn't in the bucket | Check `bash gpmap_local.sh --list` |
| `The API did not start` | The API container failed | `docker compose -p gpmap_<version> -f gpmap_local/<version>/docker-compose.yml logs api` |