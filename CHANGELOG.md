# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project follows Semantic Versioning.

## [1.0.0] - 2025-12-24
### Added
- Production-ready Unity `.gitignore` for Unity 2022 LTS and Unity 6 (6000.x)
- iOS/Android tooling ignores (Xcode, Android Studio/Gradle)
- Rider/JetBrains + Visual Studio/MSBuild ignores
- macOS + Windows OS noise ignores
- Deterministic dependency rule to keep `Packages/packages-lock.json`

### Notes
- Intended for single Unity project per repo
- Build outputs are ignored by default
