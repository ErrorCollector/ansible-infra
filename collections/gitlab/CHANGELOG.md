# Changelog

## [0.7.0](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.6.5...gitlab-v0.7.0) (2026-12-22)


### Features

* **gitlab:** add certificate renewal fallback timer ([#97](https://github.com/ErrorCollector/ansible-infra/issues/97)) ([f405b0f](https://github.com/ErrorCollector/ansible-infra/commit/f405b0f6714fa5c43cd1c69baecac169e29560e3))

## [0.6.5](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.6.4...gitlab-v0.6.5) (2026-12-18)


### Bug Fixes

* **gitlab:** update gitlab ([#92](https://github.com/ErrorCollector/ansible-infra/issues/92)) ([bf1100c](https://github.com/ErrorCollector/ansible-infra/commit/bf1100c6445593c87d2babeb7c0d592c62c2c4cb))

## [0.6.4](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.6.3...gitlab-v0.6.4) (2026-12-15)


### Bug Fixes

* **gitlab:** update gitlab/gitlab-ce docker tag to v19.6.4 ([#90](https://github.com/ErrorCollector/ansible-infra/issues/90)) ([59a6292](https://github.com/ErrorCollector/ansible-infra/commit/59a6292f111022d521b99194d426b3aefb2c7d7c))

## [0.6.3](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.6.2...gitlab-v0.6.3) (2026-12-09)


### Bug Fixes

* **gitlab:** update gitlab/gitlab-ce docker tag to v19.6.3 ([#80](https://github.com/ErrorCollector/ansible-infra/issues/80)) ([fecb45a](https://github.com/ErrorCollector/ansible-infra/commit/fecb45a72d1dd0a24bbf918637cffcc3eb79a140))
* **gitlab:** update gitlab/gitlab-runner docker tag to alpine-v19.6.2 ([#70](https://github.com/ErrorCollector/ansible-infra/issues/70)) ([a05b0f5](https://github.com/ErrorCollector/ansible-infra/commit/a05b0f59f5bf87ef631f8c09320eebe3e6440038))

## [0.6.2](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.6.1...gitlab-v0.6.2) (2026-11-26)


### Bug Fixes

* **gitlab:** update gitlab/gitlab-ce docker tag to v19.6.2 ([#65](https://github.com/ErrorCollector/ansible-infra/issues/65)) ([48b0018](https://github.com/ErrorCollector/ansible-infra/commit/48b00185814fd5f877163153d00eb9dc59575efd))

## [0.6.1](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.6.0...gitlab-v0.6.1) (2026-11-24)


### Bug Fixes

* **gitlab:** update gitlab/gitlab-runner docker tag to alpine-v19.6.1 ([#63](https://github.com/ErrorCollector/ansible-infra/issues/63)) ([56dea11](https://github.com/ErrorCollector/ansible-infra/commit/56dea11955fcba826921b3bc93c25a2d31a3e186))

## [0.6.0](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.5.2...gitlab-v0.6.0) (2026-11-21)


### ⚠ BREAKING CHANGES

* **gitlab:** gitlab_backup_image is gone and the role refuses to run while it is set. Move the sidecar into gitlab_compose_extra_services with the same service name and definition to keep the container as it is.

### Features

* **gitlab:** extra compose services instead of the backup sidecar ([#56](https://github.com/ErrorCollector/ansible-infra/issues/56)) ([fb5a169](https://github.com/ErrorCollector/ansible-infra/commit/fb5a1694eefe99a8c5f0b773df272da92f8fe469))

## [0.5.2](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.5.1...gitlab-v0.5.2) (2026-11-21)


### Bug Fixes

* **gitlab:** keep the backup sidecar running and plans working ([#54](https://github.com/ErrorCollector/ansible-infra/issues/54)) ([b282b8a](https://github.com/ErrorCollector/ansible-infra/commit/b282b8ac7dcb75631ef78709710dd22044e90640))

## [0.5.1](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.5.0...gitlab-v0.5.1) (2026-11-20)


### Bug Fixes

* **deps:** update dependency awslabs/amazon-ecr-credential-helper to v0.13.0 ([#44](https://github.com/ErrorCollector/ansible-infra/issues/44)) ([a2bf97c](https://github.com/ErrorCollector/ansible-infra/commit/a2bf97c9789ad15e1a04920fa6ab667727a62dd3))
* **deps:** update postgres docker tag to v16.16 ([#45](https://github.com/ErrorCollector/ansible-infra/issues/45)) ([b19e533](https://github.com/ErrorCollector/ansible-infra/commit/b19e533bdc28939fc65b1f877dbf07569c21b07d))
* let Renovate cover every pinned version ([#39](https://github.com/ErrorCollector/ansible-infra/issues/39)) ([e3f574e](https://github.com/ErrorCollector/ansible-infra/commit/e3f574e9016b2f2ea9b8ae7849184b8b148b2ad1))

## [0.5.0](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.4.0...gitlab-v0.5.0) (2026-11-20)


### Features

* **gitlab:** deploy the GitLab server from its own CI job ([#33](https://github.com/ErrorCollector/ansible-infra/issues/33)) ([466be63](https://github.com/ErrorCollector/ansible-infra/commit/466be63fc7d391c81788bfbac7931a18ae82e42f))

## [0.4.0](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.3.0...gitlab-v0.4.0) (2026-11-20)


### Features

* export the deployed collection version per host ([#31](https://github.com/ErrorCollector/ansible-infra/issues/31)) ([8484473](https://github.com/ErrorCollector/ansible-infra/commit/8484473f772d21f9b00d422dcafa8de5f20d44b9))

## [0.3.0](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.2.0...gitlab-v0.3.0) (2026-11-20)


### Features

* **gitlab:** gitlab server role, local deploys only ([#27](https://github.com/ErrorCollector/ansible-infra/issues/27)) ([9822f77](https://github.com/ErrorCollector/ansible-infra/commit/9822f77e88a5fe121088a5a3de52d03c439679ff))

## [0.2.0](https://github.com/ErrorCollector/ansible-infra/compare/gitlab-v0.1.0...gitlab-v0.2.0) (2026-11-20)


### Features

* **gitlab:** gitlab_runner role ([#25](https://github.com/ErrorCollector/ansible-infra/issues/25)) ([4060d42](https://github.com/ErrorCollector/ansible-infra/commit/4060d4223f5e71a8b017d2d1a5b05fc692744505))
