# Changelog

## [0.7.4](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.7.3...v0.7.4) (2026-12-30)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#79](https://github.com/JorisJonkers-dev/auth-ui/issues/79)) ([bf4858e](https://github.com/JorisJonkers-dev/auth-ui/commit/bf4858e534a77ba9415732e916f7d7345ef417c9))
* **deps:** update minor and patch dependencies ([#78](https://github.com/JorisJonkers-dev/auth-ui/issues/78)) ([8a28499](https://github.com/JorisJonkers-dev/auth-ui/commit/8a284991751d13da55813e7d7914ff94f9483921))

## [0.7.3](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.7.2...v0.7.3) (2026-11-19)


### Bug Fixes

* **docker:** build on nginx 1.31.9 from the nginx/nginx-unprivileged namespace ([#81](https://github.com/JorisJonkers-dev/auth-ui/issues/81)) ([08d43c4](https://github.com/JorisJonkers-dev/auth-ui/commit/08d43c41c3c1d24ad7fe67694bcf9eb7f2c34b9c))

## [0.7.2](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.7.1...v0.7.2) (2026-11-12)


### Bug Fixes

* **deps:** update minor and patch dependencies ([#73](https://github.com/JorisJonkers-dev/auth-ui/issues/73)) ([e9f391d](https://github.com/JorisJonkers-dev/auth-ui/commit/e9f391dc852b133ce578a7b542be118f0a0c96ad))
* **hygiene:** never cancel a run of the required hygiene checks ([#77](https://github.com/JorisJonkers-dev/auth-ui/issues/77)) ([5a80f46](https://github.com/JorisJonkers-dev/auth-ui/commit/5a80f4667a19cb43b963eef3c231fefd7c9e14ea))

## [0.7.1](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.7.0...v0.7.1) (2026-11-11)


### Bug Fixes

* **deps:** pin dependencies ([#51](https://github.com/JorisJonkers-dev/auth-ui/issues/51)) ([3d91ffb](https://github.com/JorisJonkers-dev/auth-ui/commit/3d91ffbb6017b573f7a1b26750dd3bf3d6b632c2))
* **deps:** update minor and patch dependencies ([#54](https://github.com/JorisJonkers-dev/auth-ui/issues/54)) ([87d00d7](https://github.com/JorisJonkers-dev/auth-ui/commit/87d00d718c9b399cd95f95324b3dfe169270f5e3))

## [0.7.0](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.6.0...v0.7.0) (2026-10-23)


### Features

* serve the sign-in UI from the unprivileged nginx on 8080 ([#57](https://github.com/JorisJonkers-dev/auth-ui/issues/57)) ([5d76c89](https://github.com/JorisJonkers-dev/auth-ui/commit/5d76c8970e377ca7172b43917f9d43cca55d95b8))

## [0.6.0](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.5.0...v0.6.0) (2026-09-21)


### Features

* **auth:** label the sign-in field as username or email ([#45](https://github.com/JorisJonkers-dev/auth-ui/issues/45)) ([6ba8ff7](https://github.com/JorisJonkers-dev/auth-ui/commit/6ba8ff7b9364275174d407e7f2f5f8873f869d40))


### Bug Fixes

* **auth:** report the status when a request is rejected without a body ([#43](https://github.com/JorisJonkers-dev/auth-ui/issues/43)) ([31b6c60](https://github.com/JorisJonkers-dev/auth-ui/commit/31b6c60c41761e758ef50f54dce547b73f65c367))

## [0.5.0](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.4.4...v0.5.0) (2026-09-19)


### Features

* **auth:** reset a forgotten password from the sign-in page ([#42](https://github.com/JorisJonkers-dev/auth-ui/issues/42)) ([ba4f381](https://github.com/JorisJonkers-dev/auth-ui/commit/ba4f3815f7bec6fdbd32de27599626483274148b))

## [0.4.4](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.4.3...v0.4.4) (2026-08-27)


### Bug Fixes

* **platform:** make render-local.sh able to run ([#23](https://github.com/JorisJonkers-dev/auth-ui/issues/23)) ([374b138](https://github.com/JorisJonkers-dev/auth-ui/commit/374b138260f93ab637691bc2ff93000d6cbab625))

## [0.4.3](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.4.2...v0.4.3) (2026-08-19)


### Bug Fixes

* **ci:** bump the reusable workflow pins so job timeouts apply ([#20](https://github.com/JorisJonkers-dev/auth-ui/issues/20)) ([bfdb41d](https://github.com/JorisJonkers-dev/auth-ui/commit/bfdb41de874fe19f092cbabbbd760129e33d5d88))

## [0.4.2](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.4.1...v0.4.2) (2026-08-19)


### Bug Fixes

* **ci:** restore the arm64 image build ([#16](https://github.com/JorisJonkers-dev/auth-ui/issues/16)) ([0824ed9](https://github.com/JorisJonkers-dev/auth-ui/commit/0824ed9894b4f9c69957c4b954f34410914c9ae8))

## [0.4.1](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.4.0...v0.4.1) (2026-07-10)


### Bug Fixes

* **platform:** use apps-core layer (apps-stateless not in allowed set) ([#13](https://github.com/JorisJonkers-dev/auth-ui/issues/13)) ([798425e](https://github.com/JorisJonkers-dev/auth-ui/commit/798425ed62de001a02dd2c36b80f6bab215bded2))

## [0.4.0](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.3.0...v0.4.0) (2026-07-10)


### Features

* **platform-deploy:** adopt deploy-platform publish flow ([60247cf](https://github.com/JorisJonkers-dev/auth-ui/commit/60247cfe81e7e59cf5a9d6054748fa3b8240ebbf))

## [0.3.0](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.2.0...v0.3.0) (2026-06-29)

### Features

- apply auth-ui program sweep ([#3](https://github.com/JorisJonkers-dev/auth-ui/issues/3)) ([1cd1cdb](https://github.com/JorisJonkers-dev/auth-ui/commit/1cd1cdb61ff092d22bfaa8720309acca3fa7402c))

## [0.2.0](https://github.com/JorisJonkers-dev/auth-ui/compare/v0.1.0...v0.2.0) (2026-06-29)

### Features

- adopt @extratoast/vue-web-commons in the UIs ([dd02d50](https://github.com/JorisJonkers-dev/auth-ui/commit/dd02d501b3946e9c7d540ff08fc455af85ca042d))
- fix OAuth2 session auth, enforce 2FA, expand testing ([#40](https://github.com/JorisJonkers-dev/auth-ui/issues/40)) ([1105b19](https://github.com/JorisJonkers-dev/auth-ui/commit/1105b1921482eae563f512776a68dafb4c1c4e27))
- migrate auth-ui to JorisJonkers-dev ([#1](https://github.com/JorisJonkers-dev/auth-ui/issues/1)) ([94ac0c0](https://github.com/JorisJonkers-dev/auth-ui/commit/94ac0c084d7db88be604494958ee1327be849186))

### Bug Fixes

- **ui:** mobile-safe sign-in centering + viewport-fit ([#697](https://github.com/JorisJonkers-dev/auth-ui/issues/697)) ([4ffb12f](https://github.com/JorisJonkers-dev/auth-ui/commit/4ffb12f666c2d90e9b516e7e64803608bbaaf3b5))

### Performance Improvements

- **ui:** nginx cache headers for index.html + consistent image caching ([#165](https://github.com/JorisJonkers-dev/auth-ui/issues/165)) ([cc4adb9](https://github.com/JorisJonkers-dev/auth-ui/commit/cc4adb984f38be5982acd764cd3a433da195c8d3))
