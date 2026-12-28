## [3.2.3](https://github.com/dlstadther/agentsmith/compare/v3.2.2...v3.2.3) (2026-12-28)


### Bug Fixes

* **code-reviewer:** keep the outcome-review main session small ([#18](https://github.com/dlstadther/agentsmith/issues/18)) ([90d865d](https://github.com/dlstadther/agentsmith/commit/90d865d9de342684d9f043fc0f191091553b1339))

## [3.2.2](https://github.com/dlstadther/agentsmith/compare/v3.2.1...v3.2.2) (2026-12-25)


### Bug Fixes

* **code-reviewer:** support AGENTS.md without CLAUDE.md ([#17](https://github.com/dlstadther/agentsmith/issues/17)) ([9a5df9b](https://github.com/dlstadther/agentsmith/commit/9a5df9b770cb802ac8ddcbbaaf7c59690c90abe9))

## [3.2.1](https://github.com/dlstadther/agentsmith/compare/v3.2.0...v3.2.1) (2026-12-24)


### Bug Fixes

* **beads:** ignore bd gate lock files ([#15](https://github.com/dlstadther/agentsmith/issues/15)) ([5273dd0](https://github.com/dlstadther/agentsmith/commit/5273dd069d3fc95abe9e0a74ac07fac28eeca4fa)), closes [#14](https://github.com/dlstadther/agentsmith/issues/14)

# [3.2.0](https://github.com/dlstadther/agentsmith/compare/v3.1.0...v3.2.0) (2026-12-18)


### Features

* **code-reviewer:** shrink AI banners to one collapsed line ([#13](https://github.com/dlstadther/agentsmith/issues/13)) ([215a86c](https://github.com/dlstadther/agentsmith/commit/215a86cde75b282ffe584446fed0d2acd9314ec3))

# [3.1.0](https://github.com/dlstadther/agentsmith/compare/v3.0.0...v3.1.0) (2026-12-18)


### Features

* **code-reviewer:** add design-review skill for draft direction feedback ([#12](https://github.com/dlstadther/agentsmith/issues/12)) ([8402a51](https://github.com/dlstadther/agentsmith/commit/8402a514780f1d34e769099d63e66ba9e8cf1d33))

# [3.0.0](https://github.com/dlstadther/agentsmith/compare/v2.6.0...v3.0.0) (2026-12-16)


* feat(code-reviewer)!: move address-pr-comments into the code-reviewer plugin ([#11](https://github.com/dlstadther/agentsmith/issues/11)) ([625d560](https://github.com/dlstadther/agentsmith/commit/625d560830e82a9e9f599f65dea46cca0e6be982))


### BREAKING CHANGES

* the agentsmith-pr-comments plugin is gone. The skill is now
agentsmith-code-reviewer:address-pr-comments. The marketplace renames map
moves existing installs. If the skill is missing after an update, run
/plugin install agentsmith-code-reviewer@dlstadther-agentsmith.

# [2.6.0](https://github.com/dlstadther/agentsmith/compare/v2.5.0...v2.6.0) (2026-12-16)


### Features

* **code-reviewer:** add outcome-review skill and shared review parts ([#10](https://github.com/dlstadther/agentsmith/issues/10)) ([3390203](https://github.com/dlstadther/agentsmith/commit/3390203b67100c2bb7f20c888c7121fa6bf741df))

# [2.5.0](https://github.com/dlstadther/agentsmith/compare/v2.4.0...v2.5.0) (2026-12-03)


### Features

* **icons:** add agentsmith icon and per-plugin icons ([#9](https://github.com/dlstadther/agentsmith/issues/9)) ([b541e8a](https://github.com/dlstadther/agentsmith/commit/b541e8a1cf5847f1dba6494466c9870e980d0399))

# [2.4.0](https://github.com/dlstadther/agentsmith/compare/v2.3.0...v2.4.0) (2026-12-02)


### Features

* **code-reviewer:** add oss-review skill for outside contributions ([#8](https://github.com/dlstadther/agentsmith/issues/8)) ([d7c41f4](https://github.com/dlstadther/agentsmith/commit/d7c41f45cb00f4eceac3a311a0642e009d7ecb0c))

# [2.3.0](https://github.com/dlstadther/agentsmith/compare/v2.2.1...v2.3.0) (2026-10-02)


### Features

* **pr-comments:** check ripple effects of each fix across the PR ([#7](https://github.com/dlstadther/agentsmith/issues/7)) ([c85cd90](https://github.com/dlstadther/agentsmith/commit/c85cd90d45831d15b405c0480b7556332e7c7584))

## [2.2.1](https://github.com/dlstadther/agentsmith/compare/v2.2.0...v2.2.1) (2026-09-29)


### Bug Fixes

* **pr-comments:** use -F for file reply bodies in gh api ([81d94dd](https://github.com/dlstadther/agentsmith/commit/81d94ddb174d3a1e72571d78a9a3d2a81c05c788))

# [2.2.0](https://github.com/dlstadther/agentsmith/compare/v2.1.0...v2.2.0) (2026-09-21)


### Features

* **project-eval:** add safety-audit skill and plugin ([f6ccd61](https://github.com/dlstadther/agentsmith/commit/f6ccd6123212ecd1b7c41b3ab8d5091bb21819dc))

# [2.1.0](https://github.com/dlstadther/agentsmith/compare/v2.0.0...v2.1.0) (2026-09-18)


### Features

* **code-reviewer:** add agentsmith-code-reviewer plugin with dillon-reviewer skill ([4f90866](https://github.com/dlstadther/agentsmith/commit/4f908665adcdd0c9bb316e31b73d45aa92ec478a))

# [2.0.0](https://github.com/dlstadther/agentsmith/compare/v1.4.0...v2.0.0) (2026-07-09)


* feat!: merge agentsmith-to-beads into agentsmith-refinement, add critique-plan skill ([9ed1993](https://github.com/dlstadther/agentsmith/commit/9ed199309f18f11c9cd60cada9207ce66baafb5d))


### BREAKING CHANGES

* the agentsmith-to-beads plugin id no longer exists.
Existing installs must run `/plugin uninstall agentsmith-to-beads` and
`/plugin install agentsmith-refinement@dlstadther-agentsmith` to
regain the to-beads skill (now agentsmith-refinement:to-beads) and
gain the new critique-plan skill.

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01QiRSdxtNAhxdNhWR1PKmK7

# [1.4.0](https://github.com/dlstadther/agentsmith/compare/v1.3.0...v1.4.0) (2026-07-08)


### Features

* **pr-comments:** add address-pr-comments skill ([#6](https://github.com/dlstadther/agentsmith/issues/6)) ([9f346fa](https://github.com/dlstadther/agentsmith/commit/9f346fa1ae5b08703bbd49b5db350840ad21776c))

# [1.3.0](https://github.com/dlstadther/agentsmith/compare/v1.2.1...v1.3.0) (2026-07-01)


### Features

* **marketplace:** split single plugin into independently installable plugins ([0c0418e](https://github.com/dlstadther/agentsmith/commit/0c0418eb8e8c00cfbb4f5588d8cd28b7d8b8f8ee))

## [1.2.1](https://github.com/dlstadther/agentsmith/compare/v1.2.0...v1.2.1) (2026-06-29)


### Bug Fixes

* **superset-pr-review:** add CLI reference and expand agent prompts from slash-commands to text ([3270728](https://github.com/dlstadther/agentsmith/commit/3270728b3d20c4373c9008f446fecf3cba8c50e6))

# [1.2.0](https://github.com/dlstadther/agentsmith/compare/v1.1.0...v1.2.0) (2026-06-26)


### Features

* **superset-pr-review:** add Superset PR workspace skill ([ae5b7a9](https://github.com/dlstadther/agentsmith/commit/ae5b7a96c1a9ac558237902286d6989265410acb))

# [1.1.0](https://github.com/dlstadther/agentsmith/compare/v1.0.0...v1.1.0) (2026-04-21)


### Features

* **to-beads:** rename from-spec to to-beads, drop command, fix description formatting ([2f87b34](https://github.com/dlstadther/agentsmith/commit/2f87b34284309790d6c2cc2fc4e84c3fd2865ab2))

# 1.0.0 (2026-04-18)


### Bug Fixes

* use GitHub App token to bypass branch protection for semantic-release ([#5](https://github.com/dlstadther/agentsmith/issues/5)) ([fa04709](https://github.com/dlstadther/agentsmith/commit/fa04709f944df2902c37da20a6fce16dadda50e6))
* use npm install instead of npm ci in Makefile ([#4](https://github.com/dlstadther/agentsmith/issues/4)) ([3315dec](https://github.com/dlstadther/agentsmith/commit/3315dec4593d0e0452cfa60a183fdc056ca3e409))


### Features

* automated semantic versioning via conventional commits ([#3](https://github.com/dlstadther/agentsmith/issues/3)) ([ec55a6c](https://github.com/dlstadther/agentsmith/commit/ec55a6c72721b4834fbba8280c1e7790bdbe0b66))
* empty commit to bump version ([c9c7553](https://github.com/dlstadther/agentsmith/commit/c9c75538ea7ca3df6a0d6db6319cc847b56fbf09))
* init agentsmith marketplace plugin ([f941530](https://github.com/dlstadther/agentsmith/commit/f941530db6a819fcb42f9d71ed998e3ee5657a90))
* remove review-pr command ([#2](https://github.com/dlstadther/agentsmith/issues/2)) ([b7aa9e4](https://github.com/dlstadther/agentsmith/commit/b7aa9e48c6ebbf378df0ed55a923a81dc408a56b))
