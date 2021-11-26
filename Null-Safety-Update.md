Support for [null safety](https://dart.dev/null-safety) is maintained in the [`publish-prep`](https://github.com/PDFTron/pdftron-flutter/tree/publish-prep) branch. Eventually, the branch will be merged into `master`.

**The steps below use `publish-prep`. After `publish-prep` is merged into `master`, replace all the steps with `master`.**

## Maintenance

### Updating `publish-prep` from `master`

1. Checkout `publish-prep` branch.
2. Update your Flutter version so that it is >=2.0.0. 
3. In the terminal, run `flutter pub get` and `flutter packages get`.
4. Merge `master` into `publish-prep`.
5. Fix any merge conflicts that might arise.
6. On the Dart side, go through each new API that was added in the merge. [If a variable is optional/nullable, write its type as `T?`](#coding-with-null-safety).

### Coding with Null Safety

Null safety means that types cannot be null by default. If a variable is optional or can be null, you must write it as `T?`.

#### Viewer methods in `DocumentView` and `PdftronFlutter`
* Optional parameters of type `T` become `T?`.
* A return type `T` that is not `void` becomes `T?`.

#### Classes in `options.dart`
* Optional fields of type `T` become `T?`.
* If the field can be obtained from a JSON, using [`Annot.fromJson()`](https://github.com/PDFTron/pdftron-flutter/blob/master/lib/options.dart) or similar methods, it is automatically considered as optional.

To learn about null safety syntax and logic in detail, see [Understanding null safety](https://dart.dev/null-safety/understanding-null-safety).

### Dartdoc

Dartdoc is used to create API documentation from the source code (similar to JSDoc). This documentation is used in [pub.dev](https://pub.dev/packages/pdftron_flutter) page.

**Note:** For the forseeable future, API.md is the official source of this library's API documentation, not Dartdoc comments.

Basics (see [full list of rules/conventions](https://dart.dev/guides/language/effective-dart/documentation)):
* All lines in Dartdoc comments begin with `///`.
* Make the first sentence of the comment its own paragraph.
* Dartdoc supports markdown syntax, but it should not be heavily used within comments.

**To generate docs locally:**
1. In the root directory, run `flutter pub global activate dartdoc` or `dart pub global activate dartdoc`.
2. A warning may appear. If so, follow the warning's suggested fix. For example:
```
Warning: Pub installs executables into $HOME/.pub-cache/bin, which is not on your path.
You can fix that by adding this to your shell's config file (.bashrc, .bash_profile, etc.):

  export PATH="$PATH":"$HOME/.pub-cache/bin"
```
3. Run `dartdoc`.
4. Run the following command (an HTTP server is required to use the search function): 
```
dart pub global activate dhttpd
dhttpd --path doc/api
```
5. Open `http://localhost:8080` in your browser.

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

1. All changes are made on the [`publish-prep`](https://github.com/PDFTron/pdftron-flutter/tree/publish-prep) branch.
2. Package follows the [pubspec format](https://dart.dev/tools/pub/pubspec) and [proper layout conventions](https://dart.dev/tools/pub/package-layout).
3. The [version number](https://dart.dev/tools/pub/publishing#publishing-prereleases) of the incoming change must be different from the latest version on pub.dev. Use `beta` until `publish-prep` has been merged into `master` (for example, `1.0.0-beta.2`). 
4. A brief description of the changes within the new version is included in CHANGELOG.md. Follow the existing format of the CHANGELOG.md.
5. All Dart code is formatted to pub.dev's requirements. Run `flutter format .` to check whether this is true.
6. The package meets pub.dev standards by performing a dry run in the terminal:  `dart pub publish --dry-run`.
7. The pub points remain the same or increase. Run `dart pub global activate pana` or `flutter pub global activate pana` and then `pana` to check the points.
8. Any updates to the branch due to the above commands should be pushed to the remote repo.

### Publishing a new version
1. If you are signed in to pub.dev on a personal account, log out by running `dart pub logout`.
2. In terminal, run `dart pub publish`. 
3. When prompted, sign in to pub.dev as pubdev@pdftron.com (Ask Shirley for the password).
4. Check pub.dev to ensure that it reflects the new update (may take a few minutes).

See [Dart: Publishing packages](https://dart.dev/tools/pub/publishing) for more information.