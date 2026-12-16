# Changelog

All notable changes to Rare2FAIR are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed (2026-12-16 images): incomplete data from the Internal transformation

**If you run R2F Internal, update to these images and run the transformation again, even if your last
run looked fine.** Earlier images could leave Virtuoso with only part of your data.

- **Tables that took over 60 seconds to transform were processed twice, and only about 200 rows were
  loaded.** The daemon's call to the RDF transformer was silently re-sent after 60 s. The second run
  deleted the first run's working files (an `ENOENT` error in the log), so only one chunk of rows was
  loaded, and no error was shown. The daemon no longer re-sends, and the transformer now refuses a
  second request for the same table while one is running.
- **Loading into Virtuoso could lose or misplace data on large tables.** Three problems are fixed:
  - Some records were only partly loaded (85 of 5,000 in our test).
  - Triples without a named graph went into Virtuoso's `urn:dummy` graph and built up there with every
    load. They now go into the install's own graph, which is replaced on each load. Your first load
    with the new images also clears `urn:dummy`.
  - A failed load could leave the store empty while the page still reported success.
- **Each load now replaces the previous one only once the new data is fully in.** If loading fails, the
  page shows an error, and the previous data stays.
- Tested with a 5,000-row table: one trigger, all 5,000 records complete. A forced failure partway
  through the load left the previous data untouched.

### Security (2026-12-16 images)

- **All component images refreshed to `fairdatasystems/*:2026-12-16`**, re-pinned by content digest in
  the compose templates; `R2F/Security/` (register and scans) refreshed from our internal release
  process, with the 2026-12-03 scans archived under `security_scan_output/old/`. No reachable
  CRITICAL. The register went from 110 to 119 findings: 3 new in the RDF transformer's Node.js
  dependencies (two `cross-spawn` HIGHs that only affect Windows, so are not reachable here, and a
  `glob` MEDIUM we are tracking), and 6 in the MongoDB image's bundled Go tools (not reachable).
- **Virtuoso no longer has a port on the host, in Internal or External.** Nothing used it: every
  container reaches Virtuoso over the install's own Docker network. Neither installer asks for a
  Virtuoso port any more. The README "Checking and querying your data" sections now use
  `docker compose exec virtuoso isql`, run as `dba`, instead of a browser.
- **The back-end Docker network is now internal**, in both Internal and External. Virtuoso, MongoDB,
  the CARE-SM toolkit and the RDF transformer cannot reach the internet. In Internal only the daemon
  has internet access, to fetch the CARE-SM-2 mapping; in External, the FDP server and its web client.
  Existing installs keep their old network setup until reinstalled; the data fix above needs only the
  new images.
- Mark Wilkinson asked why Virtuoso's port was published at all, which started this, and decided to
  make the back-end networks internal.

### Security (2026-12-03 images)

- **All component images refreshed to `fairdatasystems/*:2026-12-03`**, re-pinned by content digest in
  the compose templates; `R2F/Security/` (register and scans) refreshed from our internal release
  process, with the previous scans archived under `security_scan_output/old/`. No reachable CRITICAL;
  the register went from 145 to 110 open findings. FDP server 11 HIGH -> 1, transformation daemon
  6 -> 0, CARE-SM-2 toolkit 2 -> 0.
- **Our image builds now always rebuild the operating-system layer from scratch.** Earlier builds could
  reuse cached layers, so some images kept OS packages (OpenSSL, BusyBox, git) older than the fixed
  versions Alpine already published. If you are running an older tag, update to this one.
- **The FDP server image is now based on the current upstream FAIR Data Point**, and includes a fix
  for deleting a Catalog that contains several kinds of child records (previously the delete stopped
  part-way and the Catalog could no longer be deleted; offered upstream as FAIRDataTeam/FAIRDataPoint
  PR #1084).

### Changed

- **ERDERA configuration (`R2F/FDP_Configs/ERDERA_Base`), for new installs:**
  - Distribution and Catalog schemas are now actually installed. Distribution no longer inherits the
    Resource schema (DCAT 3), so Distributions no longer require theme, keyword, language, publisher
    and contact point; title and licence are mandatory, description optional, and more than one
    access URL is allowed.
  - The HealthDCAT-AP namespace is corrected (`http://healthdataportal.eu/ns/health#`); health
    categories come from the EHDS Art. 51 vocabulary.
  - Health category, health theme, spatial coverage and personal data are optional for Datasets in
    general and mandatory for Biobanks and Patient Registries, which are now also Datasets
    (`dcat:Dataset`), are linked from Catalogs with `dcat:dataset`, and can hold Distributions.
  - Example values (IRIs) moved from field labels into the help text, because the FDP web form
    lower-cases labels.
- The vulnerability register's `ACCEPT` decision is now called `NOT REACHABLE` (same meaning: the vulnerable
  code can't be reached in our deployment). "Accepted" reads as "known risk, tolerated", which it never
  meant. 29 rows relabelled, nothing else changed; the partner legend in `R2F/Security/VULNERABILITY_TRIAGE.md`
  now also says that the `ExposureTier` 3 rows rest on a judgment about the whole bundled component.

## [2.0.0] - 2026-11-06

Full migration onto the architecture Sextans Suite has been running since its own 2.0.0-3.2.0
releases, ported now that it's been tested there for several months. Every component image is
also freshly rebuilt/rescanned as of this release (`fairdatasystems/*:2026-11-06`).

### Changed

- **Internal: GraphDB → Virtuoso, CARE-SM v1 → CARE-SM-2.** `graph-db-repo-manager` (the bootstrap
  component that created a GraphDB repository via its REST API) is gone entirely — Virtuoso has no
  separate "repository" concept; isolation between installs comes from each running its own
  Virtuoso container/volume. `install-internal.sh` now prompts for and sets a Virtuoso `dba`
  password (minimum 12 characters) instead of GraphDB's separate security-enablement step, and a
  one-time SQL script (`virtuoso-initdb/lockdown-anonymous-sparql.sql`) locks down anonymous
  `/sparql` reads on first database creation. The transformation pipeline (`cde-box-daemon`,
  `yarrrml-rdfizer`, `caresm`) now runs the CARE-SM-2 Toolkit (images `cdeb2`/`care2`, up from the
  CARE-SM v1-based `cdeb`/`care`) — including CARE-SM-2's custom-datatype support
  (`R2F-internal/data/custom/<name>.csv` + matching YARRRML) and auto-pulled, smoke-tested upstream
  mapping updates on every transformation trigger. The two stale, committed
  `R2F-internal/data/CARE_yarrrml*.yaml` files are removed — the pipeline generates these at
  runtime now, they were never meant to be static repo content.
- **External: GraphDB → Virtuoso**, same architecture change as Internal, plus MongoDB
  authentication is now enabled by default (`MONGO_INITDB_ROOT_USERNAME`/`_PASSWORD`, a freshly
  generated password per install) and the FDP server's JWT signing secret is generated fresh per
  install (`openssl rand -hex 64`) rather than a fixed shared value.
- `FDP_Configs/ERDERA_Base/Dockerfile` now runs as a non-root `erdera` user (parity with Sextans
  Suite — this had fallen out of sync).

### Added

- **Published partner-facing vulnerability transparency documentation**, in a new `R2F/Security/`
  folder: `vulnerability-register.csv`, the backing per-image Trivy scan output, and a
  `VULNERABILITY_TRIAGE.md` explaining in plain terms how to read the `Decision`/`ExposureTier`
  columns for a deploy decision. Linked from the top-level README and the "Securing your server"
  section of both `Internal-install/README.md` and `External-install/README.md`. Mirrored from
  the same scan/triage process Sextans Suite publishes under its own `Security/` folder — this
  repo has no build/patch tooling of its own, just the published results, carried forward at each
  release.

### Fixed

- **`care2` (CARE-SM-2 Toolkit) shipped an unpatched Alpine OS layer** (1 CRITICAL + ~18 HIGH,
  all OS-layer — its Dockerfile never ran `apk upgrade`). Fixed upstream, rebuilt, rescanned
  clean, re-pushed under the same `fairdatasystems/care2:2026-11-06` tag used by this release — no
  compose file changes needed, since the tag didn't change.

- **`install-internal.sh`'s data-folder permissions now cover files added after install, not just
  what's present at install time.** `cde-box-daemon`/`yarrrml-rdfizer` run as a fixed container UID
  that generally won't match the host user, so the installer opens `R2F-internal/data` to any
  local user (`chmod -R o+rwX`) — previously a one-time step that never touched anything you added
  later (a new CSV, a `data/custom/` folder you create yourself), which could make a transformation
  fail against a brand-new file. The installer now also sets a default ACL (`setfacl`, when the
  `acl` package is available) so new files/folders inherit the same permissions automatically, with
  a printed warning and manual fallback when `setfacl` isn't available. Ported from the same fix in
  Sextans Suite ([wilkinsonlab/Sextans-Suite#5](https://github.com/wilkinsonlab/Sextans-Suite/issues/5)).

## [1.0.0] - 2026-07-10

### Added

- `FDP_Configs/ERDERA_Base/run-erdera-configuration.sh` — wrapper script for the ERDERA FDP configuration step, ported from Sextans Suite, so users no longer have to answer an interactive prompt that `docker compose` can't actually deliver keystrokes to.

### Fixed

- `Internal-install/install-internal.sh` and `External-install/install-external.sh` now auto-detect whether the host provides the `docker compose` plugin or the standalone `docker-compose` binary, and use whichever is available (parity with Sextans Suite).
- GraphDB bootstrap containers now bind to the port chosen during the install questionnaire (`GDB_PORT`) instead of a hardcoded `7200`, preventing a bind failure when GraphDB's default port is already in use on the host.
- `install-internal.sh` no longer leaves a stray temp compose file behind after bootstrapping (the cleanup line was a no-op string instead of an `rm` call).
- `FDP_Configs/ERDERA_Base/docker-compose.yml` now requires `FDP_PORT` via the environment instead of silently hanging on an interactive prompt.
- `FDP_Configs/ERDERA_Base/docker-compose.yml` referenced a nonexistent `markw/erdera-fdp-config:latest` tag; corrected to the actual published `:0.0.1` tag, matching Sextans Suite.

### Removed

- Dead `external: true` volume declarations in the production `docker-compose-template.yml` files for both Internal-install and External-install, referencing volumes no service in those files actually used.

### Docker Images

- `markw/erdera-fdp-config:0.0.1` — content unchanged this release; this image is shared verbatim with the Sextans Suite project, and both repos' Docker Compose files are kept pointing at the same tag.
