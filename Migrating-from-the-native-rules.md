The new Apple rules in this repository are not merely a port of the existing rules from Java to Skylark; they also aim to simplify and make more consistent the public API of those rules. This document has been written to provide guidance for existing users of rules like `ios_application` to migrate to the new rules.

## Add the `rules_apple` repository to your workspace

Update your `WORKSPACE` file to depend on this repository, updating the `tag` if necessary to point to a different release:

```python
git_repository(
    name = "build_bazel_rules_apple",
    remote = "https://github.com/bazelbuild/rules_apple.git",
    tag = "0.0.1",
)
```

## Update your `BUILD` files

Unlike the native rules, which are implicitly defined by Bazel, the new ones must be loaded from the repository explicitly. Update your `BUILD` files to load whichever rules you need. For example:

```python
load("@build_bazel_rules_apple//apple:ios.bzl",
     "ios_application",
     "ios_extension")
load("@build_bazel_rules_apple//apple:watchos.bzl",
     "watchos_application",
     "watchos_extension")
```

Once you've loaded the new rules, you will still need to make modifications to your targets; the attributes on the old and new rules do **not** map one-to-one. The sections below describe the changes you'll need to make in more detail.

## Keeping old targets and new targets side-by-side

You may wish to retain your old build targets and new targets during your migration period, if you don't wish to tackle the entire migration at once. You can do this by *aliasing* the new rules when you load them:

```python
load("@build_bazel_rules_apple//apple:ios.bzl",
     new_ios_application="ios_application")

ios_application(
    name = "MyApp",
    ...
)

new_ios_application(
    name = "MyAppMigrated",
    ...
)
```

## Old and new targets cannot be intermixed

Migration to the new rules is all-or-nothing for an app and its extensions. In other words, a new `ios_application` cannot include a native `ios_extension` or vice versa.

## Xcode project generation is no longer supported

The new rules do not generate `.xcodeproj` files and the explicit `objc_xcodeproj` rule does not work with them. We recommend using [Tulsi](http://tulsi.bazel.build/) to generate an Xcode project that works with Bazel and with the new rules.

## Do not use `objc_binary`

The new rules eliminate the paired binary/application rules, so `objc_binary` is no longer required or used. Instead, the new `ios_application`, et al. implicitly create a binary target for you (using `apple_binary` instead of `objc_binary`). It is unlikely that you should ever need to refer to this binary directly, but if you do, you can use the label `:{name}.apple_binary`, where `{name}` is the name of your application/extension target.

Since `objc_binary` required at least one file in its `srcs`, it was commonplace to stash an app's `main.m` file there. This limitation does not apply to `apple_binary`, and the application/extension rules do not support a `srcs` attribute. Instead, put your `main.m` in another `objc_library` target (an existing one or its own).

The `deps` attribute of your application/extension target should then consist of all `*_library` targets that need to be linked into your application/extension.

In other words, if you have targets that look like this:

```python
objc_binary(
    name = "MyAppBinary",
    srcs = ["main.m"],
    deps = ["//other/deps/..."],
)

ios_application(
    name = "MyApp",
    binary = ":MyAppBinary",
    # other attributes...
)
```

then a quick fix is to convert the `objc_binary` to an `objc_library` and move the new target and the `deps` of the old `objc_binary` target to the `deps` of the application rule:

```python
objc_library(
    name = "MyAppMainLib",
    srcs = ["main.m"],
    deps = ["//any/deps/main/still/needs/..."],
)

ios_application(
    name = "MyApp",
    # other attributes...
    deps = [
        ":MyAppMainLib",
        "//other/deps/...",
    ],
)
```

If you need to pass custom `linkopts` to the binary, the new application/extension rules support a `linkopts` attribute that gets passed through to the underlying `apple_binary` target.

## `bundle_id` is now mandatory

The previously optional `bundle_id` attribute on application and extension targets is now **mandatory.**

In addition, the bundle ID is validated among embedded bundles in an app. For example, the build will fail if the bundle ID of an app is not a prefix of the bundle IDs of its extensions.

## Use a custom product type for Message Extensions/Apps

Xcode internally uses a notion of "product type" to decide whether special build logic needs to occur for a particular target. Currently, the known user-exposed product types are for iOS 10 Message Extensions/Apps. If you're building one of these special product types, you need to specify it in your target using the `product_type` attribute.

The Apple build rules define an `apple_product_type` namespace that you can load from `ios.bzl`. It defines the following types:

* `messages_application`: An `ios_application` that can be used if you only want to provide integration with Messages but no other standalone application functionality. It does not contain any code of its own (its `deps` should not have any code/object files); it must include an `ios_extension` that provides the Messages functionality. This is because Apple doesn't allow you to distribute an extension by itself, so it must be wrapped in a "stub" app. This app will not be visible on the home screen; it can only be accessed through Messages. If you are building a Messages extension as part of another full application, you do not need this.

* `messages_extension`: An `ios_extension` that integrates with the Messages app. The extension can present a custom user interface and interact with the user's conversations. This extension type must contain code in its `deps`.

* `messages_sticker_pack_extension`: An `ios_extension` that provides sticker assets for Messages but no code (its `deps` should not have any code/object files).

The two Messages extension types change the behavior of the `app_icons` attribute; these extensions must use `.stickersiconset` assets instead of `.appiconset`.

Example:

```python
ios_extension(
   name = "MyCoolMessageExtension",
   # other attributes...
   product_type = apple_product_type.messages_extension,
   deps = [...],
)
```

## Debug entitlements are embedded automatically

When you build an app for the simulator with Xcode, it automatically links the entitlements (if any) into a special section in the binary; however, Bazel did not support this. Instead, we recommended that users create an inline assembly segment themselves to achieve this (see the [`entitlements` attribute here](https://bazel.build/versions/master/docs/be/objective-c.html#ios_application) for an example).

The new rules in this repository no longer require this manual step; if you build for simulator architectures, the bundling rules automatically link your entitlements into the binary.

Note that if you are maintaining your original `ios_application` alongside the new target for a short time and if you are manually adding this segment to debug builds, you may need to reärrange your library/source dependencies slightly to ensure that the manual segment is only included in the old `ios_application` to avoid the linker trying to add the segment twice.

## Device families are now required for iOS

The old `ios_{application,extension}` rules defaults to `["iphone"]` if the `families` attribute is not present. This attribute is required by `ios_{application,extension}`, so you must provide it. The possible values are the same: `iphone` and `ipad`.

For non-iOS platforms (tvOS and watchOS), the `families` attribute is not supported because there is only one device family for each of those platforms.

## Make sure your Info.plist’s `CFBundleIdentifier` is compatible

Unlike the old `ios_application` rule, we try not to unconditionally replace whole Info.plist keys (one exception is `CFBundleExecutable`, since users needn't control that) and instead relying on `$(...)` placeholder substitutions just as Xcode does. This means that a `CFBundleIdentifier` field that worked previously (by just being overwritten) may break when you migrate to the new rules.

As Xcode 7+ does, whatever value you specify in the `bundle_id` attribute of your target will be substituted for `$(PRODUCT_BUNDLE_IDENTIFIER)` (you can also use curly braces instead of parentheses) in your plist. If you have anything else in your Info.plist, you may wish to replace it with that placeholder to guarantee the correct behavior.

The new rules no longer support `$(BUNDLE_IDENTIFIER)`. Use `$(PRODUCT_BUNDLE_IDENTIFIER)` instead.

## Use the plural `infoplists` attribute instead of `infoplist`

Native bundling rules support both `infoplist` (to specify a single plist) and `infoplists` (to specify a list of them that will be merged). The new rules do not retain the singular version, so use the plural version and provide a list (even if it only contains one label).

## Move resources in application/extension targets to the libraries that use them

One major goal of the new bundling rules was to move dependencies on resources from the application to the code (i.e., library targets) that uses them. For example, an `objc_library` target containing classes that use various images and XIB files should depend on those resources itself instead of listing them in the binary or application target. This encourages cleaner code reüse, especially with code intended to be shared, because that library target can be an entirely self-contained representation of both the code and resources it needs. The application/extension rules will then contain the union of all resources used by its dependencies.

To support this, the new bundling rules in general do not offer the following resource-related attributes:

* `asset_catalogs` (exception: this is supported on `ios_extension` for sticker packs and on `watchos_application`, because these product types don't have library `deps`)
* `bundles`
* `datamodels`
* `resources`
* `storyboards` (exception: this is supported on `watchos_application`)
* `structured_resources`
* `xibs`

See the sections below for how to handle app icons, launch images, and the settings bundle.

Notice that the `strings` attribute is still available on the new bundling rules because you may want to localize your application name, which might only be referenced from your Info.plist file. Strings referenced from code, however, would be better located in the same library target with that code.

If you’re using `swift_library`, this approach isn’t yet feasible; that rule doesn’t yet have resource propagation implemented. We’re working on this alongside some other resource-based improvements, but in the meantime, a workaround would be to create an `objc_library` with a dummy source and whatever resources you need:

```python
objc_library(
  name = "Resources",
  srcs = ["@bazel_tools//tools/objc:dummy.c"],
  datamodels = [...],
  storyboards = [...],
  xibs = [...],
)

swift_library(
  name = "MySwiftLibrary",
  srcs = [...],
)

ios_application(
  name = "MyApp",
  deps = [":MySwiftLibrary", ":Resources"],
)
```

## Replace `app_icon` and `launch_image` strings with `glob`s or `filegroup`s

The native `ios_application` rule required you to specify the app icon and launch images in two places: first, by including them in your asset catalogs, then by specifying the names of the specific assets in the `app_icon` and `launch_image` attributes. The new rules do away with this duplication.

For app icons, use the `app_icons` attribute (note the plural name) to specify a `filegroup` label or a `glob` that contains *only* the contents of a `*.xcassets/*.appiconset` folder. For launch images, use the `launch_images` attribute to specify a `filegroup` label or a `glob` that contains only the contents of a `*.xcassets/*.launchimage` folder. In both cases, these files will be added to the other asset catalogs in your target, so you don’t need to add them separately.

## Resources are now processed by file extension, not attribute name

`objc_library` and related rules have a number of attributes that denote specific kinds of processed/compiled resources: `asset_catalogs`, `datamodels`, `storyboards`, `strings`, and `xibs`. Additionally, they provide a `resources` attribute that represents files that should not be processed but rather copied into the bundle root directly.

The new bundling rules ignore the originating attributes above for the purposes of determining how to act on a file, instead processing them based on their file extension. This means, for example, that a `.storyboard` file would still be compiled if it was listed in `resources` instead of `storyboards`. This should not adversely affect any users unless they were doing something that was incorrect previously (like storing PNGs in an `.xcassets` folder, including them in `resources`, and then loading them as if they were plain PNG files in the bundle instead of a compiled asset catalog).

Eventually, the resource-type-specific attributes in `objc_library` and related rules will be deprecated.

The files in `structured_resources` are currently unprocessed and relative-path-preserved as they were before. **In the future,** we will compile all `.strings` files and `.plist` files into their binary formats even if they are located in `structured_resources` (their relative paths will still be preserved; only the format of the destination file in the bundle will change).

## Call out your settings bundle explicitly

The `bundles` attribute is among the resource-oriented attributes that are not retained by the new bundling rules. However, the *settings bundle* in iOS and tvOS is special in that the bundle itself isn’t typically referenced in code, so there is no `objc_library` that makes sense to attach it to.

To resolve this, the new `ios_application` and `tvos_application` rules have a new `settings_bundle` attribute:

```python
filegroup(
    name = "SettingsBundle",
    srcs = glob(["Settings.bundle/**"]),
)

ios_application(
    name = "MyApp",
    settings_bundle = ":SettingsBundle",
    ...
)
```

This attribute ensures that the name of the bundle in your application archive is `Settings.bundle`, regardless of how the files are named in your workspace.

## Significant changes to Apple Watch apps

The structure of Apple Watch targets has been changed significantly from the native `apple_watch2_extension` rule that combines logic for both the watch "app" and the "extension". To better mirror how Xcode structures projects (and how the underlying bundles are organized), there are separate `watchos_application` and `watchos_extension` rules. Furthermore, the new rules only support watchOS 2 and higher.

The structure of a watchOS app is like that presented in Xcode: an `ios_application` points to a `watchos_application` via the `watch_application` attribute. The `watchos_application` contains resources such as the watch app icons and the interface storyboard, and uses the `extension` attribute to point to a `watchos_extension`, which contains the code dependencies for the watch.

