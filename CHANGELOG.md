# Changelog

## [2.0.1](https://github.com/sugurutakahashi-1234/issue-linker/compare/v2.0.0...v2.0.1) (2026-12-10)


### 📚 Documentation

* **readme:** add end-of-maintenance archive notice ([c6c3e4c](https://github.com/sugurutakahashi-1234/issue-linker/commit/c6c3e4cbc1f55a9248bd428a8e9e08e07dce4905))
* **readme:** add end-of-maintenance archive notice ([855ed8d](https://github.com/sugurutakahashi-1234/issue-linker/commit/855ed8d7fcd1611dfdec3222567042ae7430299b))


### 📦 Build System

* **deps:** npm の依存を 4 件上げる（oxfmt 0.80 を含む） ([#76](https://github.com/sugurutakahashi-1234/issue-linker/issues/76)) ([6821030](https://github.com/sugurutakahashi-1234/issue-linker/commit/6821030c25eabb8e854ee4522bda22ae8acdaa17))
* 検査と整形を Biome から oxlint と oxfmt に替える ([#75](https://github.com/sugurutakahashi-1234/issue-linker/issues/75)) ([826139e](https://github.com/sugurutakahashi-1234/issue-linker/commit/826139e980f318b393618b711fc8f4b2f0fac5f6))


### 🔧 Maintenance

* update bun.lock after v2.0.0 release ([0750b7e](https://github.com/sugurutakahashi-1234/issue-linker/commit/0750b7e00cd71fc2494555e3ef95b4a5a63782f9))
* 依存を上げ、Renovate と依存図の生成をやめる ([#74](https://github.com/sugurutakahashi-1234/issue-linker/issues/74)) ([c8c7a5d](https://github.com/sugurutakahashi-1234/issue-linker/commit/c8c7a5de86c77188de12e9653fdb7ad020868218))

## [2.0.0](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.5.2...v2.0.0) (2026-11-19)


### ⚠ BREAKING CHANGES

* npm パッケージの実行には Node.js 26 以上が必要です。

### ✨ Features

* 最低対応を Node.js 26 に引き上げる ([67d50aa](https://github.com/sugurutakahashi-1234/issue-linker/commit/67d50aacdc48ca9ebf4443bb8ae03b495b55b867))


### 👷 CI/CD

* 公開後は既存のロックファイルにリリース版を反映する ([#62](https://github.com/sugurutakahashi-1234/issue-linker/issues/62)) ([e2fbf02](https://github.com/sugurutakahashi-1234/issue-linker/commit/e2fbf02b5df8ec8d2aad4556bd9d7dc7731429be))

## [1.5.2](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.5.1...v1.5.2) (2026-11-19)


### 🐛 Bug Fixes

* npm の自動公開を OIDC に移行し GitHub SDK を更新 ([#61](https://github.com/sugurutakahashi-1234/issue-linker/issues/61)) ([43edd84](https://github.com/sugurutakahashi-1234/issue-linker/commit/43edd848fe0b290205a5337b949a544f75ce85d8))


### 🔧 Maintenance

* update bun.lock after v1.5.1 release ([#43](https://github.com/sugurutakahashi-1234/issue-linker/issues/43)) ([d1c5b3e](https://github.com/sugurutakahashi-1234/issue-linker/commit/d1c5b3ea847a26194c5eaccc15a12525e6318fdd))

## [1.5.1](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.5.0...v1.5.1) (2025-08-14)


### ♻️ Code Refactoring

* improve verbose logging for validation results ([#41](https://github.com/sugurutakahashi-1234/issue-linker/issues/41)) ([3fd4c35](https://github.com/sugurutakahashi-1234/issue-linker/commit/3fd4c35d00c945fd7c969199de918a04bf1582d1))

## [1.5.0](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.4.1...v1.5.0) (2025-08-14)


### ♻️ Code Refactoring

* unify glob pattern matching to use micromatch only ([#39](https://github.com/sugurutakahashi-1234/issue-linker/issues/39)) ([7d9f036](https://github.com/sugurutakahashi-1234/issue-linker/commit/7d9f036e64903dc3dfb69359b8e9083714159da8))


### ✅ Tests

* debug E2E test execution methods in CI ([#40](https://github.com/sugurutakahashi-1234/issue-linker/issues/40)) ([0aa0484](https://github.com/sugurutakahashi-1234/issue-linker/commit/0aa04841f9c5d2eadeb9713983bd3d646ba8f908))


### 🔧 Maintenance

* bump version to 1.5.0 ([7af205f](https://github.com/sugurutakahashi-1234/issue-linker/commit/7af205f12d67e575b7792d4cd28fa9267fb1b9a2))
* update bun.lock after v1.4.1 release ([#37](https://github.com/sugurutakahashi-1234/issue-linker/issues/37)) ([5bf3f51](https://github.com/sugurutakahashi-1234/issue-linker/commit/5bf3f51cd0e2ab6c65427102adfa3350341dd95d))

## [1.4.1](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.4.0...v1.4.1) (2025-08-14)


### 🔧 Maintenance

* update @biomejs/biome from 2.1.4 to 2.2.0 ([#35](https://github.com/sugurutakahashi-1234/issue-linker/issues/35)) ([244ad8b](https://github.com/sugurutakahashi-1234/issue-linker/commit/244ad8b4fd779730c0ba0a880fad10ae40bf670b))

## [1.4.0](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.3.1...v1.4.0) (2025-08-14)


### ✨ Features

* create bun.lock update PR as draft ([#34](https://github.com/sugurutakahashi-1234/issue-linker/issues/34)) ([f397c49](https://github.com/sugurutakahashi-1234/issue-linker/commit/f397c497f95c22c8015665717217ed68981ec7b2))


### 🔧 Maintenance

* update bun.lock after v1.3.1 release ([#32](https://github.com/sugurutakahashi-1234/issue-linker/issues/32)) ([ade1b86](https://github.com/sugurutakahashi-1234/issue-linker/commit/ade1b862fbe901fbde4bcb7715ffba8870c658cb))

## [1.3.1](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.3.0...v1.3.1) (2025-08-14)


### 🐛 Bug Fixes

* prevent post-release tasks from running on release-please PR updates ([#31](https://github.com/sugurutakahashi-1234/issue-linker/issues/31)) ([c94c24f](https://github.com/sugurutakahashi-1234/issue-linker/commit/c94c24f82c4c8a3e2cc5c27c09960d99c76c16b3))


### ⚡ Performance Improvements

* optimize branch validation and improve error messages ([#29](https://github.com/sugurutakahashi-1234/issue-linker/issues/29)) ([84861b3](https://github.com/sugurutakahashi-1234/issue-linker/commit/84861b3f5714db17e2c813491f2132857f825795))

## [1.3.0](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.2.0...v1.3.0) (2025-08-14)


### ⚡ Performance Improvements

* optimize branch validation workflow ([#27](https://github.com/sugurutakahashi-1234/issue-linker/issues/27)) ([a09028c](https://github.com/sugurutakahashi-1234/issue-linker/commit/a09028c1a93980709a550c0c612b3b2921ffd455))


### 🔧 Maintenance

* bump version to 1.3.0 ([1796eff](https://github.com/sugurutakahashi-1234/issue-linker/commit/1796effc831acd4afed0b30df3b535a651dd9195))

## [1.2.0](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.1.0...v1.2.0) (2025-08-14)


### ✨ Features

* add hyphen variants for skip markers ([#24](https://github.com/sugurutakahashi-1234/issue-linker/issues/24)) ([49464d1](https://github.com/sugurutakahashi-1234/issue-linker/commit/49464d1898a375c85c62333ce655a9c28de90876))


### 🔧 Maintenance

* bump version to 1.2.0 ([48a0c48](https://github.com/sugurutakahashi-1234/issue-linker/commit/48a0c485c7b821ff33b8c08c37c364b1658329f8))

## [1.1.0](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.0.1...v1.1.0) (2025-08-14)


### ✨ Features

* auto-update release PR after bun.lock sync ([#17](https://github.com/sugurutakahashi-1234/issue-linker/issues/17)) ([fe59899](https://github.com/sugurutakahashi-1234/issue-linker/commit/fe598991eda2c22d11b1a96a78bb0560b6bcc9f1))
* update bun.lock sync strategy to post-release workflow ([#21](https://github.com/sugurutakahashi-1234/issue-linker/issues/21)) ([51241d7](https://github.com/sugurutakahashi-1234/issue-linker/commit/51241d7851b76edcbbd650aee46d277d65c3a295))


### 🐛 Bug Fixes

* remove --frozen-lockfile to resolve release-please compatibility ([#22](https://github.com/sugurutakahashi-1234/issue-linker/issues/22)) ([a187598](https://github.com/sugurutakahashi-1234/issue-linker/commit/a187598354b6437ffade47dfc9057fee0a56c519))
* simplify E2E test by removing branch validation ([#23](https://github.com/sugurutakahashi-1234/issue-linker/issues/23)) ([0e2631b](https://github.com/sugurutakahashi-1234/issue-linker/commit/0e2631b1cfbe0a15eb20df403e7191c00ee0e698))


### 🔧 Maintenance

* unify changelog to root directory only ([#20](https://github.com/sugurutakahashi-1234/issue-linker/issues/20)) ([7e4ee37](https://github.com/sugurutakahashi-1234/issue-linker/commit/7e4ee37c37d559b713f982193324bf82ff7b7566))

## [1.0.1](https://github.com/sugurutakahashi-1234/issue-linker/compare/v1.0.0...v1.0.1) (2025-08-13)


### 🐛 Bug Fixes

* monorepo publish improvements and README fixes ([#14](https://github.com/sugurutakahashi-1234/issue-linker/issues/14)) ([e027b94](https://github.com/sugurutakahashi-1234/issue-linker/commit/e027b947467ef04d8752f787b98ac5af99ac680d))


### 👷 CI/CD

* update release-please branch pattern ([#16](https://github.com/sugurutakahashi-1234/issue-linker/issues/16)) ([4220ce4](https://github.com/sugurutakahashi-1234/issue-linker/commit/4220ce4203404d450f9ca4e07e70e6ff6e951a74))

## 1.0.0 (2025-08-13)


### ✨ Features

* add comment-on-issues-when-branch-pushed functionality ([#11](https://github.com/sugurutakahashi-1234/issue-linker/issues/11)) ([9227575](https://github.com/sugurutakahashi-1234/issue-linker/commit/9227575838570f3439efef443aeb550eca29e69f))
* add readme file ([2f6e8a0](https://github.com/sugurutakahashi-1234/issue-linker/commit/2f6e8a0b2fb4c366f9641735d29e6de64da381d7))
* initial project setup with monorepo structure ([#2](https://github.com/sugurutakahashi-1234/issue-linker/issues/2)) ([0f81fd9](https://github.com/sugurutakahashi-1234/issue-linker/commit/0f81fd91b27fc1f4376aa83b972ce74bfdd79c46))
* refactor to monorepo architecture with workspace packages ([#5](https://github.com/sugurutakahashi-1234/issue-linker/issues/5)) ([7bcc728](https://github.com/sugurutakahashi-1234/issue-linker/commit/7bcc728131c509a37e5b5d456e1c0858611b572d))


### 📚 Documentation

* improve README with clear value proposition ([#13](https://github.com/sugurutakahashi-1234/issue-linker/issues/13)) ([6a8cde1](https://github.com/sugurutakahashi-1234/issue-linker/commit/6a8cde1f1e207dfcf5ab0e4ea6dc0b64a47a803b))


### ♻️ Code Refactoring

* rename project from issue-number-branch to issue-linker ([#9](https://github.com/sugurutakahashi-1234/issue-linker/issues/9)) ([5db3763](https://github.com/sugurutakahashi-1234/issue-linker/commit/5db3763cff3e6cc1e88dfa1b7744de6e6546cf44))
* reorganize to issue-linker monorepo ([#8](https://github.com/sugurutakahashi-1234/issue-linker/issues/8)) ([29cfef2](https://github.com/sugurutakahashi-1234/issue-linker/commit/29cfef289ee14254366bebe227075a1f91d21388))
