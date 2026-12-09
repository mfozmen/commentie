# Changelog

## [1.0.0](https://github.com/mfozmen/commentie/compare/v0.2.1...v1.0.0) (2026-12-09)


### Bug Fixes

* cut false positives, scope the hook to the edit, make the critic work in worktrees ([#10](https://github.com/mfozmen/commentie/issues/10)) ([f148be1](https://github.com/mfozmen/commentie/commit/f148be1fe69bc5fb102826a8904494caa88f56cd))


### Documentation

* breaking changes bump the major from 1.0 on ([#12](https://github.com/mfozmen/commentie/issues/12)) ([422b135](https://github.com/mfozmen/commentie/commit/422b135261201901f151cd406daa0f1a0a2a928e))

## [0.2.1](https://github.com/mfozmen/commentie/compare/v0.2.0...v0.2.1) (2026-10-21)


### Documentation

* add npm badges to the README ([#5](https://github.com/mfozmen/commentie/issues/5)) ([ed238f3](https://github.com/mfozmen/commentie/commit/ed238f38b0a526b09d921453279705e303b7b433))

## [0.2.0](https://github.com/mfozmen/commentie/compare/v0.1.3...v0.2.0) (2026-10-21)


### Features

* add OpenCode plugin ([#2](https://github.com/mfozmen/commentie/issues/2)) ([8e9060a](https://github.com/mfozmen/commentie/commit/8e9060aa5403d44bfd80935a143159067a921c11))


### Documentation

* split Claude Code and OpenCode setup in the README ([b36dfa6](https://github.com/mfozmen/commentie/commit/b36dfa68d9cf96423019d26898e43ba301075b05))

## 0.1.3 (2026-10-19)

First tagged release.

### Features

* Comments rule skill, cleanup skill, warning-only comment critic, `check_comments.py` diff checker, opt-in after-edit hook and install skill.
* Install skill explains `check_comments.py` as a free, fast, deterministic gate before offering pre-commit or CI wiring.

### Bug Fixes

* Treat keyword-led prose as narration and catch `old:` prefixes.
* Keep comment offsets aligned when blanking string literals.
