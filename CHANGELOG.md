# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased] - 2026-02-22

### Changed
- Refactored `LabelStudioClient` and `push_yolo_to_labelstudio` to accept `port` (int) instead of `ls_url` (str); base URL is now constructed internally as `http://localhost:{port}`
- Updated all internal API calls to use `self.base_url` instead of `self.ls_url`
- Updated README, demos, and tests to use the new `port`-based interface
- Renamed environment variables: `LABELSTUDIO_URL` → `LABELSTUDIO_PORT`, `LS_TEST_URL` → `LS_TEST_PORT`

### Added
- `check_label_studio_running(port, timeout)` helper that probes the `/health` endpoint and exits early with a clear message if Label Studio is not reachable
- `run_all.sh` script to run both demos and the test suite in sequence, stopping on the first failure
- README section documenting `run_all.sh` usage and its prerequisites
