# Public release contract

Only explicitly approved builds may be published: the standard app (channel `stable`) and, since v6.3, the version with «علیکم بسنتی» (channel `alaikum`, approved by the owner). Do not publish test builds (channel `private`), signing material, credentials or development source. Keep previous approved APKs as GitHub Release assets.

1. Verify test and layout results, package identity, version, and signing certificate against the independently trusted certificate.
2. Publish the signed APK as an immutable versioned release asset. Compute SHA-256 and byte size from that exact asset.
3. Verify the public HTTPS download works. Publish metadata conforming to latest.schema.json only after verification. Send push notifications only after metadata is published.
4. For a withdrawal, set status to unavailable and release to null; do not trigger automatic downgrades.

Clients must fail closed on invalid metadata, unsupported schema or unexpected channel. Check version names numerically, reject version-code downgrades, verify file size and SHA-256, inspect package identity and version, and independently verify the APK signature against the installed/trusted signing certificate. Never treat the feed certificate or checksum alone as a trust anchor. Honor consent, connectivity preferences and Android installation confirmation. Do not delete app data or uninstall as an update method.

Feeds (one per channel; a client reads only its own and takes only an APK of its own channel):
- stable: https://raw.githubusercontent.com/mathsm9075/mamulat-releases/main/latest.json
- alaikum: https://raw.githubusercontent.com/mathsm9075/mamulat-releases/main/latest_alaikum.json

First-time installation: https://github.com/mathsm9075/mamulat-releases/releases/latest

This repository is a distribution endpoint only. Each release is published by a one-time, owner-approved job in the private source repository that verifies both APKs (bytes, SHA-256, signing certificate, package, version, channel) before the release and then each feed.
