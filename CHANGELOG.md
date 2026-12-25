# Changelog

All notable changes to this project are listed here, newest first. The sections follow
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). release-please writes each entry from
the Conventional Commit titles of the merged pull requests; do not edit entries by hand.

<!-- release-please inserts each new release above the first line that starts with "## ["
     (or "## " and a digit). Keep the "Origin" entry below as the last entry of this file. -->

## [0.2.2](https://github.com/luminare-dev/ansible-collection-infra_edge/compare/v0.2.1...v0.2.2) (2026-12-25)


### Fixed

* refresh the apt cache when the package lists are missing ([#36](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/36)) ([a02e221](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/a02e221511863d6c91791f85592294e69bd32a02)), closes [#14](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/14)

## [0.2.1](https://github.com/luminare-dev/ansible-collection-infra_edge/compare/v0.2.0...v0.2.1) (2026-10-22)


### Fixed

* record the verified release downloads in the install guide ([#12](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/12)) ([4c8f000](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/4c8f00056ed5633e37cb15a557ba635f92a95fa4))

## [0.2.0](https://github.com/luminare-dev/ansible-collection-infra_edge/compare/v0.1.0...v0.2.0) (2026-10-22)


### Added

* **restic_backup:** add the restic backup role with a restore test ([#10](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/10)) ([a4b5f23](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/a4b5f2383cecbc6d91c9965b9e2f3ccc629b7a5e))

## 0.1.0 (2026-10-22)


### Added

* add the edge playbook that composes the four roles ([#9](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/9)) ([4371f93](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/4371f933dd42068c2eacad3a536df54c7f623d48))
* **base:** add the base hardening role ([#3](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/3)) ([52996e1](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/52996e15bf0afe333b7bc09486b43f1d4cd760a0))
* **cloudflared:** add the cloudflared tunnel connector role ([#5](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/5)) ([7752af2](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/7752af2341e9343cdc686ca3fafc1a03bfc4b3ae))
* **mariadb:** add the mariadb role with local dumps ([#8](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/8)) ([357ccca](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/357ccca2f395fe8f543f34bf65f94a3500b57e09))
* **nginx:** add the nginx reverse proxy role ([#7](https://github.com/luminare-dev/ansible-collection-infra_edge/issues/7)) ([d0c05ee](https://github.com/luminare-dev/ansible-collection-infra_edge/commit/d0c05eec131c1ddaa7895809a1b476ba3c5cf99d))

## [Origin] - created from oss-template

This repository was created from
[luminare-dev/oss-template](https://github.com/luminare-dev/oss-template). Releases are listed
above this entry.
