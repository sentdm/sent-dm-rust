# Changelog

## [0.8.0](https://github.com/sentdm/sent-dm-rust/compare/v0.7.0...v0.8.0) (2026-12-28)


### ⚠ BREAKING CHANGES

* **api:** templates take and return STL documents and list their versions

### Features

* **api:** sync OpenAPI spec from production ([afa5ef3](https://github.com/sentdm/sent-dm-rust/commit/afa5ef393aba82507c605e84748e3069a097d51d))
* **api:** templates take and return STL documents and list their versions ([e7ae1db](https://github.com/sentdm/sent-dm-rust/commit/e7ae1db57be6ba198fc9284713e24d6e470ea15e))

## [0.7.0](https://github.com/sentdm/sent-dm-rust/compare/v0.6.0...v0.7.0) (2026-12-25)


### Features

* **api:** messages return scheduled_at and take agent_id, and numbers return sender_id ([4192de6](https://github.com/sentdm/sent-dm-rust/commit/4192de693713132af98b6013d2ddeaa254b714fa))


### Bug Fixes

* **sdk:** preserve Rust client compatibility across v3 schema changes ([033a004](https://github.com/sentdm/sent-dm-rust/commit/033a004301f9e9c8a216be5a4214c3610cd49b69))


### Documentation

* **changelog:** note the webhook v1 retirement in 0.6.0 ([78ebbd3](https://github.com/sentdm/sent-dm-rust/commit/78ebbd31f15c05a4d382bbe909168620927c17bb))
* **changelog:** note the webhook v1 retirement in 0.6.0 ([a585810](https://github.com/sentdm/sent-dm-rust/commit/a585810611a3fed71d80b968a5ce04d6b1912a1e))

## [0.6.0](https://github.com/sentdm/sent-dm-rust/compare/v0.5.0...v0.6.0) (2026-12-11)


### Features

* **webhooks:** version 1 webhooks are retired. `webhook_version` on the create body, `sender_profile` on the webhook response and the `WebhookSenderProfile` type are removed. ([33d1325](https://github.com/sentdm/sent-dm-rust/commit/33d13252ac94a130a8d8bae8a81d90d64fe873f1))

## [0.5.0](https://github.com/sentdm/sent-dm-rust/compare/v0.4.0...v0.5.0) (2026-12-04)


### Features

* **api:** sync OpenAPI spec from production ([7854984](https://github.com/sentdm/sent-dm-rust/commit/785498417873467fde96147c4e166e2bfed4eefd))


### Bug Fixes

* **sdk:** a free-form object keeps its keys, named or beside its properties ([4449f2d](https://github.com/sentdm/sent-dm-rust/commit/4449f2df68ab9cbfed9c509af694f08a1dd12392))

## [0.4.0](https://github.com/sentdm/sent-dm-rust/compare/v0.3.0...v0.4.0) (2026-11-27)


### Features

* **api:** sync OpenAPI spec from production ([d050803](https://github.com/sentdm/sent-dm-rust/commit/d050803239c28aff63c2b20b43d95c4d3a2b05e1))

## [0.3.0](https://github.com/sentdm/sent-dm-rust/compare/v0.2.0...v0.3.0) (2026-11-24)


### ⚠ BREAKING CHANGES

* **api:** markets move to channels.markets and 10DLC numbers to markets.add_numbers
* **api:** sync OpenAPI spec from production

### Features

* **api:** markets move to channels.markets and 10DLC numbers to markets.add_numbers ([356fbe8](https://github.com/sentdm/sent-dm-rust/commit/356fbe8aa7276c2b755f9fa2c214f9e44eecde97))
* **api:** sync OpenAPI spec from production ([817f2ba](https://github.com/sentdm/sent-dm-rust/commit/817f2ba5141af359dc8854c5e96fadb5eaad170a))


### Bug Fixes

* **sdk:** methods for the US 10DLC campaigns, numbers and market compliance ([2652f98](https://github.com/sentdm/sent-dm-rust/commit/2652f98e3556990e75bfd05705a38da4bb862b95))

## [0.2.0](https://github.com/sentdm/sent-dm-rust/compare/v0.1.0...v0.2.0) (2026-11-06)


### ⚠ BREAKING CHANGES

* **sdk:** stable names for shared models; typed methods for sender profiles, channels, compliance requirements and message cancel

### Features

* **api:** drop the resend response's duplicate schema from the snapshot ([157c5f5](https://github.com/sentdm/sent-dm-rust/commit/157c5f5f625e81991e3d9b8635ea83996ed719f9))
* **api:** sync OpenAPI spec from production ([7e1db9c](https://github.com/sentdm/sent-dm-rust/commit/7e1db9c7662378b6c468d74675d6b2204945ef39))
* **api:** sync OpenAPI spec from production (x-enum-descriptions as arrays, sent-dm-services [#2608](https://github.com/sentdm/sent-dm-rust/issues/2608)) ([f715bf4](https://github.com/sentdm/sent-dm-rust/commit/f715bf425cb647c038c8a7f057eac6334c88c64d))


### Bug Fixes

* **sdk:** add messages.resend to resend a message on its id ([9c74e2b](https://github.com/sentdm/sent-dm-rust/commit/9c74e2b9131947ef88aeb910a5fdf5d53c0bb4de))
* **sdk:** stable names for shared models; typed methods for sender profiles, channels, compliance requirements and message cancel ([e21a629](https://github.com/sentdm/sent-dm-rust/commit/e21a629641166c61899876e594931d730afd1bbd))

## 0.1.0 (2026-11-02)


### Features

* the Sent REST API from Rust, rendered from the spec ([c6dc581](https://github.com/sentdm/sent-dm-rust/commit/c6dc581b132a0dafc0d8384ba0464104a901c4e0))
