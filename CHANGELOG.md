# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added

- `tsdbenv list` shows a `Status` column with the live container state reported
  by the engine (`running`, `exited`, `paused`, `missing`, `unknown`, or `n/a`).

### Fixed

- `tsdbenv list` no longer crashes when a PostgreSQL-only environment is
  registered; the `TSDB` column shows `-` for it.

## [1.3.1] - 2026-11-20

### Added

- `tsdbenv new --shm-size SIZE` to configure the container's shared memory.

### Fixed

- PostgreSQL config parsing now strips inline comments outside quoted values.
- Startup failures report recent container logs, including when PostgreSQL is
  restarting, instead of returning only a generic readiness timeout.

### Testing

- 227 unit tests pass.
- Focused CLI flag and Docker container tests: 110 passed in each of three runs.
- GitHub Actions passed on Python 3.10, 3.11, and 3.12, with secret scanning and
  Bandit.

## [1.3.0] - 2026-11-20

### Added

- PostgreSQL-only environments with `tsdbenv new --postgres VERSION`.
- `--name` to choose a container name.

### Changed

- New containers use the `unless-stopped` restart policy so running database
  environments return after an operating system or container-engine restart.
- The README documents that the `tsdbenv list` registry persists in
  `~/.tsdbenv/containers.json` across sessions.
- `--config` settings are applied when PostgreSQL starts.
- Generated `tsdbadmin` passwords are no longer printed in connection strings.
- Progress output uses one line per phase when stdout is not a terminal.
- PostgreSQL-only containers use the official PostgreSQL image and skip
  TimescaleDB extension readiness checks.

### Fixed

- Addressed reported issues #4, #5, #7, #8, and #9.

## [1.2.0] - 2026-09-23

### Added
- Exact PostgreSQL patch releases, such as `15.18`, can be paired with exact
  TimescaleDB releases, such as `2.14.2`.
- Animated elapsed-time counters cover image preparation and container startup.
- Every container provides a Tiger Cloud-style `tsdbadmin` connection and an
  on-premises `postgres`/`postgres` connection.
- The full extension set is initialized in both the `tsdb` and `postgres`
  databases.
- `tsdbenv new --rebuild` explicitly refreshes a local image.

### Changed
- Local wrapper images select the requested TimescaleDB release from the
  official HA image instead of compiling TimescaleDB from source.
- Extension initialization now fails immediately when a required extension
  cannot be created instead of silently leaving a partially configured database.
- `new` and `connectstring` display both supported connection environments.
- Compatibility data uses its 24-hour cache instead of refreshing on every
  `new` command.
- Readiness checks query the initialized database and required extensions rather
  than matching an early PostgreSQL log message.
- The supported Python baseline is now 3.10, with CI coverage for Python 3.10,
  3.11, and 3.12.

### Fixed
- Exact PostgreSQL patch versions no longer generate nonexistent upstream image
  tags.
- First-time container creation no longer rebuilds TimescaleDB from source.
- GitHub Actions now runs portable tests with a coverage threshold matching the
  current suite.

### Removed
- The obsolete GHCR image publishing workflow. Pair-specific wrapper images are
  built and cached locally.

### Testing
- 131 portable tests pass in the GitHub Actions environment.
- Current measured coverage is 69% with a 65% required threshold.

## [1.1.0] - 2026-09-19

### Added
- Automatic loading of `.env` from the current working directory.
- `.env.example` with Docker as the default container engine.
- Regression coverage for environment loading and `tsdbadmin` role attributes.

### Changed
- `tsdbadmin` now matches Tiger Cloud's key administrator attributes:
  `NOSUPERUSER`, `CREATEROLE`, and `REPLICATION`.
- Exported environment variables take precedence over values loaded from `.env`.

### Fixed
- Initialization scripts are installed with permissions that allow PostgreSQL's
  entrypoint user to execute them.

### Testing
- 119 tests pass.
- 7 Podman-only integration tests skip when Podman is unavailable.

---

## [1.0.0] - 2026-08-20

### Added
- **Podman support** as optional container engine alongside Docker
  - `--engine docker|podman` CLI flag for explicit engine selection
  - `TSDBENV_ENGINE` environment variable for engine override (CLI > env > default)
  - Automatic socket path detection for both engines
  - Graceful test skip when Podman unavailable
  - Network mode configuration (Docker bridge vs Podman slirp4netns)
  - Full documentation in `docs/PODMAN.md`

- **Comprehensive test coverage**
  - 16 unit tests for engine selection logic and socket path resolution
  - 16 unit tests for CLI --engine option parsing
  - 9 unit tests for DockerClient engine parameter handling
  - 7 integration tests for real Podman container lifecycle
  - Total: 113+ tests with 80%+ code coverage

- **Code quality infrastructure**
  - Black code formatter with pinned version (24.1.1)
  - isort import sorter with black profile (5.13.2)
  - flake8 linter (7.0.0)
  - mypy static type checker (1.8.0)
  - pylint for additional linting (3.0.3)
  - bandit for security scanning (1.7.5)
  - GitHub Actions CI/CD workflow for all checks

- **Developer experience**
  - Pinned dev tool versions in requirements.txt for consistency
  - pyproject.toml configuration for black and isort
  - Comprehensive inline documentation
  - CLAUDE.md for future contributors

### Fixed
- Docker regression: restored `docker.from_env()` for Docker engine to support DOCKER_HOST env var, Docker contexts, rootless Docker, and Colima
- Podman socket path: use rootless socket `/run/user/$UID/podman/podman.sock` instead of rootful `/run/podman/podman.sock`
- Type annotations: fixed mypy errors with explicit `DockerClient | None` type hints
- Formatting conflicts: resolved black/isort incompatibility with isort black profile

### Architecture
- **Engine abstraction layer** (`src/tsdbenv/engine_config.py`):
  - Single source of truth for engine-to-socket mapping
  - Enum-based engine selection
  - CLI/env precedence logic
  - EngineConfig dataclass for engine-specific settings

- **Docker client initialization** (`src/tsdbenv/docker_utils.py`):
  - Engine parameter passed to DockerClient
  - Conditional logic: `docker.from_env()` for Docker, explicit socket path for Podman
  - Clear error messages when engine unavailable

- **CLI integration** (`src/tsdbenv/cli.py`):
  - Global --engine option at Click group level
  - Engine context passed to all subcommands
  - CLIState reinitialization with selected engine

### Breaking Changes
None. Docker remains default, zero impact on existing workflows.

### Testing
- All 113+ tests pass
- 80%+ code coverage
- Podman integration tests skip gracefully if socket unavailable
- No CI failures on any test

### Documentation
- `README.md` — updated with --engine flag usage
- `docs/PODMAN.md` — 391 lines covering installation, setup, network modes, troubleshooting
- `CLAUDE.md` — developer guide for future maintainers
- Inline docstrings throughout codebase

---

## [0.1.0] - 2026-08-19

Initial release with Docker support, version compatibility matrix, and container lifecycle management.
