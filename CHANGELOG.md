# Changelog

## [1.0.0-rc.9](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.8...v1.0.0-rc.9) (2026-12-15)


### Bug Fixes

* **image:** run on go-mxl 1.1.0-rc.21 ([#20](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/20)) ([d6536bb](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/d6536bbcebb7f38f8432630cbf8bff3bc0ede7c9))

## [1.0.0-rc.8](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.7...v1.0.0-rc.8) (2026-12-09)


### Bug Fixes

* **image:** run on go-mxl 1.1.0-rc.20 ([#19](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/19)) ([43da1bc](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/43da1bca979321b32a6e3e43bbb740082fd5abb3))


### Continuous Integration

* release with the DMF Access app token ([#17](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/17)) ([50494ab](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/50494abd6fea28297712684300df3af6173e6ba1))


### Miscellaneous

* license the repository under Apache 2.0 ([#16](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/16)) ([f3eada8](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/f3eada8bcf672491d5f79f3dbfb52d9a33921691))

## [1.0.0-rc.7](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.6...v1.0.0-rc.7) (2026-11-17)


### Continuous Integration

* generate an SBOM with Trivy and gate on fixable CVEs ([#14](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/14)) ([54bb0d4](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/54bb0d4296a3c1cd8a347ebff900c17c8b70e532))

## [1.0.0-rc.6](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.5...v1.0.0-rc.6) (2026-11-13)


### Dependencies

* **go-mxl:** update go-mxl to v1.1.0-rc.15 ([#12](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/12)) ([81bc52f](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/81bc52feaf987d581b47cf883accdba2eaecf3f7))

## [1.0.0-rc.5](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.4...v1.0.0-rc.5) (2026-11-09)


### Bug Fixes

* default MXL_FLOW_ID to an RFC 9562 UUID ([#9](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/9)) ([94be847](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/94be847d588fd32680c0be4e0f569d00e9ca19c1))
* **deps:** build on go-mxl 1.1.0-rc.14 and its libmxl ([#11](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/11)) ([8d7cac3](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/8d7cac3949c310c7b1e55f504de637a377799e95))

## [1.0.0-rc.4](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.3...v1.0.0-rc.4) (2026-10-22)


### Bug Fixes

* start ANC user data words right after Data_Count ([#7](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/7)) ([6675320](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/667532016777e4042ce573b1094c7c5466a82520))

## [1.0.0-rc.3](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.2...v1.0.0-rc.3) (2026-10-22)


### Bug Fixes

* **deps:** move onto go-mxl 1.1.0-rc.7 ([#5](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/5)) ([588b551](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/588b55117fa04518a6b02d3362915d6d6d91ed9e))

## [1.0.0-rc.2](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.1...v1.0.0-rc.2) (2026-08-30)


### Bug Fixes

* write the timecode in the ST 12M-2 layout ([#3](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/3)) ([7e15c70](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/7e15c70e6342dd74f17f984a605d78779fb72d0f))

## [1.0.0-rc.1](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/compare/v1.0.0-rc.0...v1.0.0-rc.1) (2026-08-27)


### Features

* ancillary-data test source writing a video/smpte291 MXL flow ([f7b23cf](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/f7b23cfba9c8a4c861607bf33543ab783ea0fb4b))
* take the NMOS group hint from the environment ([9fb5e61](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/9fb5e614ee5edc24df5290a783907269cd6a4308))


### Continuous Integration

* give release-please a token that may open a pull request ([#1](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/issues/1)) ([32b4bf2](https://github.com/qvest-digital/dmf-mf-mxl-anctestwriter/commit/32b4bf2f8a1750c1ce698027ee62190c56c815fd))
