# Changelog

## [0.4.0](https://github.com/exglade/engle-skills/compare/v0.3.0...v0.4.0) (2026-12-30)


### ✨ Features

* **clean-comments:** clear out comments that don't earn their place ([7a35969](https://github.com/exglade/engle-skills/commit/7a3596934965cb64456df07b47ea0d9d9efd075b))
* **enforce-rules:** turn written agent rules and repeated mistakes into checks ([b34e8aa](https://github.com/exglade/engle-skills/commit/b34e8aa464d058c0de7a5da9fe3fb2a013e6e1cf))
* **grill-me:** explain options in plain words, and park questions for other people ([007bab5](https://github.com/exglade/engle-skills/commit/007bab516870cc3e3641f172555029ebdf2dad67))
* **grill-me:** name terms the user is missing, and don't ask during lookups ([bb7b865](https://github.com/exglade/engle-skills/commit/bb7b865b739011d141c2543c5c7a1b813cf5e678))
* **grill-me:** restate your goal before the first questions ([01fad62](https://github.com/exglade/engle-skills/commit/01fad6295278edd97151034df528ed9c5c0660ad))
* **handoff:** date the document and tell the next agent to recheck state ([cecd6cd](https://github.com/exglade/engle-skills/commit/cecd6cd7c8bfc10d57ad2c7e51ff3639615e5f74))
* **how:** shorten to what a good explanation covers ([25efe01](https://github.com/exglade/engle-skills/commit/25efe01bc1d3290558206db796fa6d2daeb8dee5))
* **implement-spec:** keep a decision log during long runs ([91bc8d4](https://github.com/exglade/engle-skills/commit/91bc8d44dbb2d9867eef3482c2b36e98e452813b))
* **implement-spec:** report existing tests that were changed or deleted ([b553c92](https://github.com/exglade/engle-skills/commit/b553c92d638a7637cf43ebd4038d80f6c3d9c9be))
* **implement:** build from a tracker link or ID ([e9d10ca](https://github.com/exglade/engle-skills/commit/e9d10ca1dc1bf15a57a5994a80e7a156a98e58da))
* **implement:** commit, review, then squash fixes, and report changed tests ([28338f7](https://github.com/exglade/engle-skills/commit/28338f7dde0ed142e873f3696da4c4be8b8d235b))
* **principles:** add tests-earn-their-place, and trace bugs to the missing responsibility ([a0d7e91](https://github.com/exglade/engle-skills/commit/a0d7e91985e17fa60c24251bd1abd852c521e6f4))
* **principles:** catch one-off bug fixes and tests that can't fail ([3e4765c](https://github.com/exglade/engle-skills/commit/3e4765c41a5a92d187bda721039d88e84544e0ff))
* **principles:** flag unrealistic mocks, and set the bar before measuring ([139dac2](https://github.com/exglade/engle-skills/commit/139dac2e4f13be5407628e35d660efd9cce47672))
* **reflect:** hand off checks and skill edits instead of building them ([6663b9a](https://github.com/exglade/engle-skills/commit/6663b9ad50a8d1416cd9d252e8bb16f0cb8ac7de))
* **reflect:** treat transcripts as evidence and drop stale details ([d8503ba](https://github.com/exglade/engle-skills/commit/d8503bab7691089f82114f2deacb5acb8b90aae5))
* **review-code:** draft PR comments, weigh findings by likelihood, and keep QA out of findings ([ab9c7f8](https://github.com/exglade/engle-skills/commit/ab9c7f85d79efb20a5094b23f7f1dc17eb752f73))
* start planning skills from a plain request, and write specs and tickets without approval stops ([#7](https://github.com/exglade/engle-skills/issues/7)) ([792af80](https://github.com/exglade/engle-skills/commit/792af805060bbe20ed466f4b99ca187402dbe04c))
* **why:** shorten to what a good answer covers ([b62ae4a](https://github.com/exglade/engle-skills/commit/b62ae4abebfb59eff4ec0ab352916f4514df942b))
* **write-for-agents:** describe a good result instead of every step ([59f2923](https://github.com/exglade/engle-skills/commit/59f29234c20acf3364fdacd57d71b91fb642b88d))
* **write-for-agents:** drop a behavior by deleting its instruction, not adding the opposite ([469b7c4](https://github.com/exglade/engle-skills/commit/469b7c4dcd386cea57dfcd6dc0a5aa3e2a375d66))


### 🐛 Fixes

* **audit-tooling:** stop suggesting once what's left is unlikely or already covered ([3a9466c](https://github.com/exglade/engle-skills/commit/3a9466c0591448562cde95ce7302eb519d3e576e))
* **diagnose-bug:** apply the fix at the cause, not where the symptom showed ([a473118](https://github.com/exglade/engle-skills/commit/a4731187deb8d6f23f08c31a6e918462d368b6bf))
* **principles:** let the user's request beat project docs and tests ([#9](https://github.com/exglade/engle-skills/issues/9)) ([cd0beb4](https://github.com/exglade/engle-skills/commit/cd0beb4a76843ce27c683e00b71b1fcc33e0bd0b))
* **reflect:** count doubt as a correction, and rank lessons by reach ([bd5b007](https://github.com/exglade/engle-skills/commit/bd5b0073ba9cb408812ac46b0545feacab9c24f4))
* **review-code:** review new files, and disprove findings before listing ([ee623e4](https://github.com/exglade/engle-skills/commit/ee623e4d0adc977fed12a55e32b9192ae0b16f1c))
* **to-spec,to-tickets:** leave when to ask to the agent's judgment ([179ec85](https://github.com/exglade/engle-skills/commit/179ec852477a855524bae609371be8189bb0aafb))
* **unslop:** keep lists and their bold topics ([c9aa8ef](https://github.com/exglade/engle-skills/commit/c9aa8efde767d38b383e02f9873d9e6190e0134b))
* **unslop:** keep scan labels and lead with the point in team comments ([b11daab](https://github.com/exglade/engle-skills/commit/b11daab00d51aba59fdcde24b606ace6ead3c697))
* **write-for-agents:** suggest manual-only skills to the user instead of handing off ([19df062](https://github.com/exglade/engle-skills/commit/19df062737a41ce321b50c86a2fb56afdc5139b5))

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
