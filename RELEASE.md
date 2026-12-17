# Release History

*****************

## Release ONDEWO CSI Js Client 5.10.0

### Improvements

* Tracking API Version [5.10.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.10.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 5.9.2

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak authentication with offline-token start-up, the same behaviour as ondewo-csi-client-python 5.9.2: `refreshToken` in the `KeycloakTokenProvider` options hands the client a Keycloak *offline* refresh token instead of a password. The client then starts with one `grant_type=refresh_token` exchange and never sends a password grant, not even as a fallback; a refused token is never answered with a password login. Keycloak's brute-force detection counts failed LOGINS, so N processes booting at once with one technical user are a burst the realm penalises, while N refresh grants of one offline token are not.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A Keycloak configuration needs a password OR a refresh token, and the Keycloak URL, realm and client id are all-or-nothing; when both credentials are set the token wins. The password and the token are redacted from every rendering of the configuration and take part (hashed) in the shared-provider registry key, so two token-only configurations of different tenants never share a provider. The `token_expiration_in_s` window is armed on both start-up paths.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `getKeycloakTokenProvider()` shares one provider per credential set, and `createAuthUnaryInterceptor()` attaches `authorization: Bearer <token>` to every unary grpc-web call.

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A failed token refresh never ends the background refresh: any failure of the token endpoint (a 502 from a proxy, a DNS failure, a restarting Keycloak, a dead offline session) is retried with one full-jitter backoff (5 s doubling up to 300 s, measured from the moment the failure is recorded) that `getAuthorizationMetadata()` shares, and a success resets it. Concurrent callers during an outage share one in-flight refresh, so an outage costs one token request, not one per call.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A token that is still valid keeps being served when its refresh fails inside the 30 s expiry leeway; only an EXPIRED token raises `KeycloakAuthenticationError` (a `TokenError` subclass), whatever failed underneath: a transport error, a non-2xx status, a body that is not JSON or not a JSON object, a missing `access_token` or a non-numeric `expires_in`, each with the original error as its cause. A malformed response changes no provider state, and a password login whose response carries no `refresh_token` keeps the previous one, as the python SDK does.

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) One Keycloak contract across every ONDEWO client SDK, with the python SDK as the reference: the same constants, log lines and error texts. The token request is bounded by 10 s, quoted Keycloak error bodies are cut at 500 characters, a token response is reported by its field names only (never its values), and each failure logs one WARNING with the attempt number and the retry delay, the first success afterwards one INFO; no credential appears in either line.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Tests implement the cross-SDK test catalogue T01-T62 plus edge cases, on a fake token endpoint and clock, with 100 % coverage of the hand-written authentication code.
* Tracking API Version [5.9.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.9.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) ); the generated code is unchanged against 5.9.0.

*****************

## Release ONDEWO CSI Js Client 5.9.0

### Improvements

* Tracking API Version [5.9.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.9.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )
* Generated with ondewo-proto-compiler 5.17.0 (protoc 35.1); new runtime floors: `grpc-web ^2.1.1` and `google-protobuf ^4.0.3` (both bundled into `api/ondewo_csi_api.js`). grpc-web 2.1.1 limits a response to 4 MB unless `maxReceiveMessageSize` is set.

*****************

## Release ONDEWO CSI Js Client 5.7.0

### Improvements

* Tracking API Version [5.7.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.7.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 5.6.2

### Improvements

* Tracking API Version [5.6.2](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.6.2) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 5.6.0

### New Features

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Tracks
  [ONDEWO CSI API 5.6.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.6.0) (was 5.5.0). The generated
  bundle now carries:
  * `Conversations.SetCallMediaControl` (`CallMediaControlLevel` -> `SetCallMediaControlResponse`): per-call operator
    media control pushed by ondewo-sip (in-container token only), with the full effective level (`bot_muted`,
    `listening_paused`), a monotonic `generation`, a `reason` token, and in the response `applied`, `changed`,
    `stale`, `bot_playback_in_flight` and `refusal_reason`.
  * `ControlStreamResponse.media_control`, set only on media-control messages of `GetControlStream`. A client must
    handle such a message as media control and must not apply its echoed `control_status`.
* The API change is purely additive (the nlu 7.1.0, s2t 7.5.0 and t2s 6.6.0 API submodules are unchanged): a client
  built against 5.5.0 stays wire-compatible.

### Build

* Regenerated with [ondewo-proto-compiler 5.15.5](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.15.5)
  (previous release: 5.15.2). The embedded `google-protobuf` runtime stays on the 4.x line (`^4.0.2`), and
  `tests/bundleStringRoundTrip.spec.js` passes on the shipped bundle.

*****************

## Release ONDEWO CSI Js Client 5.5.5

### Improvements

* [[OND211-2443]](https://ondewo.atlassian.net/browse/OND211-2443) TLS: new `auth/grpcWebEndpoint.js`
  (`buildGrpcWebEndpoint`) builds the gRPC-web endpoint URL for the generated clients per the ONDEWO TLS contract:
  `https://` by default, plaintext `http://` only with `useSecureChannel: false`, which logs a `console.warn` naming
  `host:port`. A bare IPv6 host is bracketed (`::1` becomes `https://[::1]:8443`), a `[...]` host is kept as given, and
  a host carrying a scheme, a path or a port, a port outside 1..65535 or a non-boolean `useSecureChannel` is refused.
* [[OND211-2443]](https://ondewo.atlassian.net/browse/OND211-2443) `grpcCert`, `grpcClientCert` and `grpcClientKey`
  are refused with an error naming the option, never its value: a browser verifies the server against its own trust
  store and presents a client certificate only from its own certificate store, and a private key must never be shipped
  to a browser. Mutual TLS from a browser works with a client certificate installed in the browser / OS certificate
  store, or with the gRPC-web proxy (Envoy) terminating TLS and using mutual TLS upstream.
* [[OND211-2443]](https://ondewo.atlassian.net/browse/OND211-2443) `OfflineTokenProvider` gains `toJSON()` and a Node
  `util.inspect` hook that render the access and refresh tokens as `***REDACTED***` (a token not yet set stays `null`),
  so `JSON.stringify`, `console.log` and `util.inspect` of a provider never print a token.
* [[OND211-2443]](https://ondewo.atlassian.net/browse/OND211-2443) README: new section "TLS, mutual TLS and
  certificates" (modes, the Envoy mutual-TLS setup, why gRPC-web has no keepalive / backoff channel options, and the
  Node.js SDK for mutual TLS from code with PEM files).

### Build

* Rebuilt with [ondewo-proto-compiler 5.15.2](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.15.2)
  (previous release: 5.11.0) against the unchanged API tag [5.5.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.5.0). No message or service changed; the embedded
  `google-protobuf` 4.x runtime is refreshed, and `tests/bundleStringRoundTrip.spec.js` passes on the shipped bundle.

### Tests and release notes

* `auth/grpcWebEndpoint.spec.js` and new `auth/offlineTokenProvider.spec.js` cases cover the endpoint builder and the
  token redaction under the 100% coverage gate.
* `tests/releaseNotes.spec.js` pins the Makefile's release-notes slice, every heading's spelling, one `*****`
  separator per section and a non-empty slice for the released version.
* RELEASE.md: restored the line "Track version 2.3.1 of ONDEWO CSI API" in the 2.3.1 section, which only the GitHub
  release body had.

*****************

## Release ONDEWO CSI Js Client 5.5.4

### Bug Fixes

* **5.5.3 carried the guard for the broken-bundle defect but not the fix**, so it shipped with the
  same unusable bundle as 5.5.0-5.5.2: the `google-protobuf` pin in `src/package.json` was reverted
  to `^3.21.4` by an unrelated `git checkout --` of that file while a test-script edit was being
  undone, and the release rebuilt the bundle against the old runtime. The pin is `^4.0.2` here and
  `tests/bundleStringRoundTrip.spec.js` -- which 5.5.3 added -- passes against this bundle.
* The lesson is in the guard's own history: a test added in the same release as its fix protects
  nothing if the release publishes before the test runs. `make ondewo_release` runs the pre-commit
  hooks and `check_build`, not `npm test`, so the guard is a CI check and has to be run by hand
  before cutting a release that claims to fix what it guards.

*****************

## Release ONDEWO CSI Js Client 5.5.3

### Bug Fixes

* **5.5.0, 5.5.1 and 5.5.2 could not deserialize a single string field.**
  `api/ondewo_csi_api.js` is a self-contained browser bundle: it embeds the `google-protobuf`
  runtime installed when it was built. The proto compiler now emits
  `reader.readStringRequireUtf8()` (1907 call sites; 5.4.1 had zero), and that method does not
  exist in `google-protobuf` 3.21.4 -- which `src/package.json` pinned as `^3.21.4`, a range that
  can never resolve to the 4.x line where it was added. Every `deserializeBinary` on a message
  carrying a string threw `TypeError: reader.readStringRequireUtf8 is not a function`.
* The runtime pin is `^4.0.2` now and the bundle is rebuilt against it. No generated message code
  and no proto content changed.
* **A guard was added, because nothing in this repository could see the defect.** The `.proto`
  sources, the generated `_pb.js`, the auth suite and its 100% coverage gate were all correct --
  only the bundle's embedded runtime was wrong, so only a test that loads the SHIPPED BUNDLE and
  decodes a message could catch it. `tests/bundleStringRoundTrip.spec.js` evaluates the bundle in a
  `vm` with no `require` available and round-trips a string with multi-byte characters; it is
  verified falsifiable against the published 5.5.2 bundle, which fails it.

*****************

## Release ONDEWO CSI Js Client 5.5.2

### Bug Fixes

* **Release integrity: 5.5.1 published the Keycloak refresh fix to npm but its git tag did not
  contain it.** `make build` copies `auth/` into the published package, so the artifact carried the
  fix, while the release target's `git add` list named `api`, `Makefile`, `src`, `RELEASE.md`, the
  two package manifests and the submodules -- and not `auth/`. Building 5.5.1 from its tag therefore
  produced different code than installing 5.5.1 from npm. `auth/` is in that list now.
* The code is otherwise identical to 5.5.1: the same bounded, jittered backoff on the background
  token refresh. Nothing to change when upgrading; 5.5.2 exists so the tag and the artifact agree.

*****************

## Release ONDEWO CSI Js Client 5.5.1

### Bug Fixes

* A failed background token refresh no longer ends token renewal for the life of the process.
  `scheduleRefresh` ran only on the success path, so a single transient Keycloak failure left no timer
  armed: the access token then lapsed and every later call failed `UNAUTHENTICATED` until the
  application logged in again. The stale token keeps working until it expires, which is what made the
  defect silent.
* The failure path now re-arms with bounded exponential backoff and full jitter -- 5 s doubling to a
  300 s ceiling, with the actual wait drawn uniformly from `[base, ceiling]` -- rather than at the 1 s
  scheduling floor. The jitter is load-bearing at ondewo's fan-out: one client per call container means
  N clients whose refreshes fail in the same instant would otherwise retry in lockstep against a realm
  they all share.
* A successful refresh resets the backoff ladder, and the bounded-deadline and `stop()` guards still
  apply to every re-arm.
* An `onRefreshError` handler that throws no longer kills the refresh loop, and its error no longer
  escapes the timer callback as a process-fatal `unhandledRejection`.

*****************

## Release ONDEWO CSI Js Client 5.5.0

### Improvements

* Built against [ondewo-csi-api 5.5.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.5.0), which tracks ondewo-nlu-api 7.1.0 (was 7.0.0) and ondewo-s2t-api 7.5.0 (was 7.4.0).
* `ondewo/csi/conversation.proto` is unchanged in that API release, so the CSI service surface is identical and this client stays wire-compatible with its predecessor. What grows is the vendored surface it re-exports: `speech-to-text.proto` gains the `VadMethod` and `TsdMethod` enums and the `Silero` and `WespeakerTsd` messages (voice-activity and turn-shift detection configuration), and `rag.proto` gains `RagCrawlerIncrementalConfig`.

*****************

## Release ONDEWO CSI Js Client 5.4.1

### Bug Fixes

* [[OND221-2830]](https://ondewo.atlassian.net/browse/OND221-2830) Regenerated with [ondewo-proto-compiler 5.13.0](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.13.0).
* [[OND221-2830]](https://ondewo.atlassian.net/browse/OND221-2830) No change to how the auth helper is consumed: this package ships a webpack bundle rather than a public-api barrel, and the auth helper is a Node-only `undici` consumer that does not belong in a browser bundle. It ships as its own CommonJS entry and is imported directly (`require('<pkg>/auth/offlineTokenProvider')`).
* [[OND221-2830]](https://ondewo.atlassian.net/browse/OND221-2830) Tooling: `conventional-pre-commit` now runs before `giticket` at the commit-msg stage - with giticket first, its `[OND221-2830] fix: ...` rewrite was no longer valid Conventional Commits and every commit on a ticket branch failed. `README.md` is prettier-ignored where `.prettierrc` sets `useTabs` and markdownlint's MD010 de-tabs the same blocks, and the codegen `docker run` invocations no longer pass `-it`, which fails outside a TTY.

*****************

## Release ONDEWO CSI Js Client 5.4.0

### Improvements

* Tracking API Version [5.4.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.4.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 5.2.0

### Improvements

* Tracking API Version [5.2.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.2.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 5.1.0

### Improvements

* Tracking API Version [5.1.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.1.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 5.0.0

### Improvements

* Tracking API Version [5.0.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.0.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 3.0.0

### Improvements

* Tracking API Version [3.0.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/3.0.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Js Client 2.3.1

### Improvements

* Tracking API Version [2.3.1](https://github.com/ondewo/ondewo-csi-api/releases/tag/2.3.1) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )
* Track version 2.3.1 of [ONDEWO CSI API](https://github.com/ondewo/ondewo-csi-api/releases/2.3.1)
* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) - Implemented automated release for GitHub and NPM
* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) - Added pre-commit hooks and adjusted files to them

*****************
