Support for [null safety](https://dart.dev/null-safety) is maintained in the [`publish-prep`](https://github.com/PDFTron/pdftron-flutter/tree/publish-prep) branch. Eventually, the branch will be merged into `master`.

**The steps below use `publish-prep`. After `publish-prep` is merged into `master`, replace all the steps with `master`.**

## Maintenance

### Coding with Null Safety

Null safety means that types cannot be null by default. If a variable is optional or can be null, you must write it as `T?`.

#### Viewer methods in `DocumentView` and `PdftronFlutter`
* Optional parameters of type `T` become `T?`.
* A return type `T` that is not `void` becomes `T?`.

#### Classes in `options.dart`
* Optional fields of type `T` become `T?`.
* If the field can be obtained from a JSON, using [`Annot.fromJson()`](https://github.com/PDFTron/pdftron-flutter/blob/master/lib/options.dart) or similar methods, it is automatically considered as optional.

To learn about null safety, refer to [this article](https://dart.dev/null-safety/understanding-null-safety).

### Dartdoc

Dartdoc is used to create API documentation from the source code (similar to JSDoc). This documentation is used in [pub.dev](https://pub.dev/packages/pdftron_flutter) page.

**Note:** For the forseeable future, API.md is the official source of this library's API documentation, not Dartdoc comments.

[Conventions](https://dart.dev/guides/language/effective-dart/documentation):
* All lines in Dartdoc comments begin with `///`.
* Make the first sentence of the comment its own paragraph.
* Dartdoc supports markdown syntax, but it should not be heavily used within comments.

To test Dartdoc locally:
1. In the root directory, run `flutter pub global activate dartdoc` or `dart pub global activate dartdoc`.
2. Run `dartdoc`.

### Example

New code and comments can be modelled off of the snippet below:

```dart
  /// Extracts XFDF annotation string from the current document.
  ///
  /// If [annotationList] is null, export all annotations from
  /// the document; else export the valid ones specified.
  static Future<String?> exportAnnotations(List<Annot>? annotationList) async 
```

For further examples, refer to the existing code and comments in `publish-prep`.

## Publishing to pub.dev

Major updates to the library should be published on the Dart package manager [pub.dev](https://pub.dev/packages/pdftron_flutter). 

### Preparing to publish

**The steps below are for working with `publish-prep`. After `publish-prep` is merged into `master`, replace all the steps with `master`.**

Before publishing to pub.dev, ensure the following:

1. Your changes have been added to [`publish-prep`](https://github.com/PDFTron/pdftron-flutter/tree/publish-prep) branch. 
2. Package follows the [pubspec format](https://dart.dev/tools/pub/pubspec) and [proper layout conventions](https://dart.dev/tools/pub/package-layout).
3. The [version number](https://dart.dev/tools/pub/publishing#publishing-prereleases) of the incoming change must be different from the latest version on pub.dev. Use `beta` until `publish-prep` has been merged into `master` (for example, `1.0.0-beta.2`). 
4. Include the new version in CHANGELOG.md with a brief description of the changes. Follow the existing format of the CHANGELOG.md.
5. The package meets pub.dev standards by performing a dry run in the terminal:  `dart pub publish --dry-run`.

### Publishing a new version
1. If you are signed in to pub.dev on a personal account, log out by running `dart pub logout`.
2. In terminal, run `dart pub publish`. 
3. When prompted, sign in to pub.dev as pubdev@pdftron.com (Ask Shirley for the password).
4. Check pub.dev to ensure that it reflects the new update (may take a few minutes).

See [Dart: Publishing packages](https://dart.dev/tools/pub/publishing) for more information.