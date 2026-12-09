# Changelog

## [0.6.0](https://github.com/mtsaas/joinery/compare/joinery-v0.5.0...joinery-v0.6.0) (2026-12-09)


### Features

* copy a screenshot of the canvas to the clipboard ([df490db](https://github.com/mtsaas/joinery/commit/df490dbbc4a03e087d35893f1aea903303adb402))
* copy a screenshot of the canvas to the clipboard ([24e733c](https://github.com/mtsaas/joinery/commit/24e733c1156c5c68ddc8697bf56f66bac7c2aa23))

## [0.5.0](https://github.com/mtsaas/joinery/compare/joinery-v0.4.0...joinery-v0.5.0) (2026-11-25)


### Features

* branches in version history, drawn as a git-style graph ([cb6e381](https://github.com/mtsaas/joinery/commit/cb6e381ce4735fa778a90a9ce635b30e078cb4ed))
* branches in version history, drawn as a git-style graph ([cba2ee7](https://github.com/mtsaas/joinery/commit/cba2ee7ceac53a0d6447156fa14dcf1d06ee3efb))
* delete a branch by right-clicking any of its versions ([b289083](https://github.com/mtsaas/joinery/commit/b289083a79b578ad320707daf5ada7634c4cde3b))
* delete branches, from version history and over MCP ([4541e69](https://github.com/mtsaas/joinery/commit/4541e691877fd10f9093ee355643d3ca6324dfdc))
* **mcp:** list, create and check out branches ([ed48be4](https://github.com/mtsaas/joinery/commit/ed48be4f60b3656a0218d0ee2cf45401730e0da5))
* show index, notes and schema changes in the diff ([ba73577](https://github.com/mtsaas/joinery/commit/ba735777d5207d9b47431fc0634b2e1673e0b362))
* show index, notes and schema changes in the diff ([e19aaf0](https://github.com/mtsaas/joinery/commit/e19aaf054e73d1d33b6d2f3ded439e7a7e8a2985))


### Bug Fixes

* give Relationship an explicit init so Xcode 26 builds ([c99e309](https://github.com/mtsaas/joinery/commit/c99e309122857a44f0ce64c2192b762e62548536))
* split diff report expressions Xcode 26 couldn't type-check in time ([a963382](https://github.com/mtsaas/joinery/commit/a963382bdd2085e931424ff5950e2dcec61f1c33))

## [0.4.0](https://github.com/mtsaas/joinery/compare/joinery-v0.3.2...joinery-v0.4.0) (2026-11-04)


### Features

* compound foreign keys, as one key in SQL and one FK mark on adjacent columns ([#34](https://github.com/mtsaas/joinery/issues/34)) ([c1bb009](https://github.com/mtsaas/joinery/commit/c1bb009383cbaff6822917556b5b0bbe4146788e))
* **mcp:** name data models by ID, so assistants can work on separate models at once ([#32](https://github.com/mtsaas/joinery/issues/32)) ([afefa38](https://github.com/mtsaas/joinery/commit/afefa387ca05c359685f419bd6a1b72a7144eacf))

## [0.3.2](https://github.com/mtsaas/joinery/compare/joinery-v0.3.1...joinery-v0.3.2) (2026-11-03)


### Performance Improvements

* pan by moving what's drawn, not drawing it again ([#28](https://github.com/mtsaas/joinery/issues/28)) ([b92494c](https://github.com/mtsaas/joinery/commit/b92494cfe8383f0c0f95c2d32be70c102181debe))

## [0.3.1](https://github.com/mtsaas/joinery/compare/joinery-v0.3.0...joinery-v0.3.1) (2026-11-01)


### Performance Improvements

* solid tables again, so big models pan fast ([#26](https://github.com/mtsaas/joinery/issues/26)) ([8ee8371](https://github.com/mtsaas/joinery/commit/8ee8371dfa9aa12054e8f2f4f7412c70be7a287d))

## [0.3.0](https://github.com/mtsaas/joinery/compare/joinery-v0.2.0...joinery-v0.3.0) (2026-11-01)


### Features

* named versions, any two compared, and layout while comparing ([#18](https://github.com/mtsaas/joinery/issues/18)) ([4fb4df5](https://github.com/mtsaas/joinery/commit/4fb4df5863dc614f1862cfe22c48f164a21f2dca))
* presence over UDP beside each WebSocket, and the relay's two benchmarks ([#22](https://github.com/mtsaas/joinery/issues/22)) ([658b768](https://github.com/mtsaas/joinery/commit/658b768f2a9e9536bd8835bab2b53c1d39351e9b))
* System Settings-style settings window, and canvas themes ([#20](https://github.com/mtsaas/joinery/issues/20)) ([202a5b3](https://github.com/mtsaas/joinery/commit/202a5b34ec974941ce15a6d14f43f8ab9c465246))


### Bug Fixes

* keep a review's change in the version history, and show the zoom percentage ([5055c1d](https://github.com/mtsaas/joinery/commit/5055c1d84e9ac3ab805158a6d5f9fc6d01ac8db0))

## [0.2.0](https://github.com/mtsaas/joinery/compare/joinery-v0.1.0...joinery-v0.2.0) (2026-10-29)


### ⚠ BREAKING CHANGES

* earlier copies don't update to this one, and don't recognize its data models as theirs.

### Features

* com.mtsaas.joinery identifiers, a new update key, and a relay on this Mac by default ([80294e3](https://github.com/mtsaas/joinery/commit/80294e3758c10732c3928447f99256a00222e216))
* updates through GitHub releases ([988691c](https://github.com/mtsaas/joinery/commit/988691c9ec455a2d4d1ef461ea3baa585a05cae0))
