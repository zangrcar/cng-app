# GasFuel Map

Native Android map utility for finding gas-fuel stations (Italy at launch), checking reported prices and handing navigation to Google Maps. GasFuel Map is the approved release name, pending store-name and trademark clearance. Kotlin, Jetpack Compose, MapLibre Native, Room and OkHttp. The original PWA is archived; the native application on main is authoritative.

- [Existing product and interaction design](DESIGN.md)
- [Historical implementation and device verification](PROGRESS.md)
- [Public release preparation](docs/release-plan.md)
- [Developer offline map pipeline](tools/offline-map/README.md)
- [Current task tracker](https://github.com/zangrcar/cng-app/issues)

The full Italy offline PMTiles map has been generated and rendered on a physical Android device in the personal build. Public map downloading, CNG/LPG/LNG support and Google Play publication are planned, not implemented or released. Offline map rendering does not provide offline place search or new route calculation. Additional countries may be considered based on user requests and verified data availability.

## Development

Use the repository's verified Gradle wrapper, pinned toolchain/version catalog and approved Android SDK. Exact clean-environment prerequisites, dependency checks and CI are part of release preparation. Existing commands: `./gradlew testDebugUnitTest`, `./gradlew lintDebug`, `./gradlew assembleDebug`; device checks require a controlled emulator or authorized physical device. No claim that these commands have been rerun for this planning revision.

No public release or hosting account has been configured by this planning change.
