## Preparing to publish

Before publishing to pub.dev, ensure the following:

1. Your changes have been added to [`publish-prep`](https://github.com/PDFTron/pdftron-flutter/tree/publish-prep) branch. The branch required for publishing may change in the future and this wiki will be updated accordingly.
2. Package follows the [pubspec format](https://dart.dev/tools/pub/pubspec) and [proper layout conventions](https://dart.dev/tools/pub/package-layout).
3. The version number of the incoming change must be different from the latest version on pub.dev. 
4. Include the new version in CHANGELOG.md with a brief description of the changes. Follow the existing format of the CHANGELOG.md.
5. That package meets pub.dev standards by performing a dry run:  `dart pub publish --dry-run`.

## Publishing a new version
Run `dart pub publish` and then check pub.dev to ensure that it reflects the new update.

See [Dart: Publishing packages](https://dart.dev/tools/pub/publishing) for more information.