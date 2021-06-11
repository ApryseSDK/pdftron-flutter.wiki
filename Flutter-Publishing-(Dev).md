## Preparing to publish

Before publishing to pub.dev, ensure the following:

1. Package follows the [pubspec format](https://dart.dev/tools/pub/pubspec) and [proper layout conventions](https://dart.dev/tools/pub/package-layout).
2. The version number of the incoming change must be different from the latest version on pub.dev. 
3. Include the new version in CHANGELOG.md with a brief description of the changes. Follow the existing format of the CHANGELOG.md.
4. That package meets pub.dev standards by performing a dry run:  `dart pub publish --dry-run`.

## Publishing a new version
Run `dart pub publish` and then check pub.dev to ensure that it reflects the new update.

See [Dart: Publishing packages](https://dart.dev/tools/pub/publishing) for more information.