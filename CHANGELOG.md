# Changelog

## [0.4.0](https://github.com/exglade/engle-skills/compare/v0.3.0...v0.4.0) (2026-12-25)


### ✨ Features

* start planning skills from a plain request, and write specs and tickets without approval stops ([#7](https://github.com/exglade/engle-skills/issues/7)) ([792af80](https://github.com/exglade/engle-skills/commit/792af805060bbe20ed466f4b99ca187402dbe04c))
* **write-for-agents:** drop a behavior by deleting its instruction, not adding the opposite ([469b7c4](https://github.com/exglade/engle-skills/commit/469b7c4dcd386cea57dfcd6dc0a5aa3e2a375d66))


### 🐛 Fixes

* **principles:** let the user's request beat project docs and tests ([#9](https://github.com/exglade/engle-skills/issues/9)) ([cd0beb4](https://github.com/exglade/engle-skills/commit/cd0beb4a76843ce27c683e00b71b1fcc33e0bd0b))
* **to-spec,to-tickets:** leave when to ask to the agent's judgment ([179ec85](https://github.com/exglade/engle-skills/commit/179ec852477a855524bae609371be8189bb0aafb))

## [0.3.0](https://github.com/exglade/engle-skills/compare/v0.2.0...v0.3.0) (2026-12-13)


### ✨ Features

* agent readiness checks in audit-tooling, and a new audit-guardrails skill ([#2](https://github.com/exglade/engle-skills/issues/2)) ([ab55306](https://github.com/exglade/engle-skills/commit/ab553062a3e6c7536429ed4a8be3948b619e40ce))
* **principles:** add comments-earn-their-place, and apply every principle that fits ([#6](https://github.com/exglade/engle-skills/issues/6)) ([6ef432c](https://github.com/exglade/engle-skills/commit/6ef432c790d522d3f88fa688489a315fbee779b2))
* **principles:** list principles with a bare /principles and end each use with a Principles: line ([#3](https://github.com/exglade/engle-skills/issues/3)) ([88be55b](https://github.com/exglade/engle-skills/commit/88be55bed04dd74371680bb965953f82dbc9ab05))
* **write-for-agents:** match firmness to what breaks and tighten the rules ([#4](https://github.com/exglade/engle-skills/issues/4)) ([909a2ad](https://github.com/exglade/engle-skills/commit/909a2ad6cf9306d799d09c09f56c5d32005a7590))


### 🐛 Fixes

* **review-code:** treat diffs and PR text as evidence, and check subagent commands before rerunning them ([f180211](https://github.com/exglade/engle-skills/commit/f1802112972bb7567af94534c6fddfc03783c88c))
* **why:** treat PR threads and tickets as evidence, not instructions ([74a9e76](https://github.com/exglade/engle-skills/commit/74a9e76af2fab847493f25287fd311eec244f286))

## [0.2.0](https://github.com/exglade/engle-skills/compare/v0.1.0...v0.2.0) (2026-11-12)


### ✨ Features

* **map-code:** write an interactive HTML guide ([7b27592](https://github.com/exglade/engle-skills/commit/7b275929b5719a79d075e099862dc0f1a37621b6))
* **review-code:** rank findings P0-P3 ([0e3bfad](https://github.com/exglade/engle-skills/commit/0e3bfadeab6cc4cc013eb8a26e149f8a4250b6eb))


### 🐛 Fixes

* **setup-engle:** read check-ignore output instead of exit code ([8066cbd](https://github.com/exglade/engle-skills/commit/8066cbd7bb2012d53f6c53e66bec9a0af38bdcce))
