# Public release contract

Only explicitly approved stable builds may be published. Do not publish private pilots, signing material, credentials or development source. Keep previous approved APKs as GitHub Release assets.

1. Verify test and layout results, package identity, version, and signing certificate against the independently trusted certificate.
2. Publish the signed APK as an immutable versioned release asset. Compute SHA-256 and byte size from that exact asset.
3. Verify the public HTTPS download works. Publish metadata conforming to latest.schema.json only after verification. Send push notifications only after metadata is published.
4. For a withdrawal, set status to unavailable and release to null; do not trigger automatic downgrades.

Clients must fail closed on invalid metadata, unsupported schema or unexpected channel. Check version names numerically, reject version-code downgrades, verify file size and SHA-256, inspect package identity and version, and independently verify the APK signature against the installed/trusted signing certificate. Never treat the feed certificate or checksum alone as a trust anchor. Honor consent, connectivity preferences and Android installation confirmation. Do not delete app data or uninstall as an update method.

Feed: https://raw.githubusercontent.com/mathsm9075/mamulat-releases/main/latest.json

First-time installation: https://github.com/mathsm9075/mamulat-releases/releases/latest

This repository is a distribution endpoint only. The updater, cross-repository publishing workflow and push notifications require separate implementation/configuration. No release is available at initialization.
