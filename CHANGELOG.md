## Unreleased

- Tooling: Flutter 3.50.3 in `.tool-versions` and CI (`pull_request.yml`). The package and example `analysis_options.yaml` exclude build output, as Flutter 3.50 writes it on `pub get`. The minimum SDK constraints are unchanged.
- Tooling: CI (`pull_request.yml`) reads the Flutter version from `.tool-versions` instead of a hard-coded `flutter-version`, so a Flutter bump only edits `.tool-versions`. The step fails if the `flutter` line is missing.
- Tooling: the example app builds on Flutter 3.50. Android moves to AGP 9.3.1, Gradle 9.5.0, Kotlin 2.4.21 and Java 17 (Flutter 3.50 rejects AGP below 9.1.1), and the iOS project takes the migrations Flutter applies on build (UIScene lifecycle). The library itself is unchanged.
- Example dependencies: `flutter_lints` ^2.0.0 → ^6.0.0 and `cupertino_icons` ^1.0.2 → ^2.0.0 (both lint- and build-clean, no code changes), and the example lockfile is refreshed (`freezed` 4.0.3, `analyzer` 14.7.0 and their transitive packages; `material_ui` 1.11.1 / `cupertino_ui` 1.1.7 were already locked). The library is unchanged.
- Example lockfile: `material_ui` 1.12.0 (was 1.11.1). The library is unchanged.
- Example lockfile: `material_ui` 1.13.0 (was 1.12.0) and `cupertino_ui` 1.1.8 (was 1.1.7). The library is unchanged.
- Example lockfile: `material_ui` 1.14.0 (was 1.13.0), `analyzer` 14.8.0 (was 14.7.0) and `_fe_analyzer_shared` 112.0.0 (was 111.0.0). The library is unchanged.

## 2.1.0

- **BREAKING** Requires Flutter 3.47 or newer (was 3.38.6). Imports `package:material_ui` instead of the deprecated `package:flutter/material.dart`, so `material_ui: ^1.8.0` is a new dependency. Files that only need widgets import `package:flutter/widgets.dart` instead of `cupertino.dart` or `material.dart`. The Dart SDK floor stays `>=3.9.0`.
- `SizeAnimation` passes `SizeTransition.alignment` instead of the deprecated `axisAlignment`, mapped the way Flutter maps it, so items animate exactly as before. `SizeAnimation`'s own `axisAlignment` parameter is unchanged.
- Tooling: CI fails on analyzer infos (`dart analyze --fatal-infos`) and runs `flutter test`. `.tool-versions` moves to Flutter 3.50.0.
- Tooling: removed the upstream `publish.yml` workflow, which published to pub.dev on any `v*` tag push, and set `publish_to: none`. This fork is consumed as a git dependency and must never be published.
- Tooling: CI (`pull_request.yml`) uses `actions/checkout@v7` (was v3, which ran on the retired Node 16 runtime) and pins Flutter 3.50.0 through `subosito/flutter-action`'s `flutter-version` input. The old `version: 3.3.7` input was ignored, so CI silently ran the latest stable.

## 2.0.0

VESPR fork of [canopas/animated_reorderable_list](https://github.com/canopas/animated_reorderable_list) 1.3.0. Version 2.0.0 isn't an upstream release.

## BREAKING CHANGE

- `itemBuilder` now requires a `KeyedWidget` return which guarantees a key is assigned.

### Features

- Sliver support via `SliverAnimatedListView`.

### Bug Fixes

- Fix `TypeError: Null check operator used on a null value` crash during animation transitions
- New change to `itemBuilder` prevents issues caused by widgets without a key (which cannot work with a reorderable list)
- Add proper null/attached checks in `_itemOffsetAt` to prevent crashes when items are removed during animation
- Guard `updateItemPosition` callback against stale indices in `childrenMap`
- Check `mounted` before using `AnimationController`s in async callbacks, so disposing the widget during an animation no longer throws

## 1.3.0

### Performance Improvement

- Reduced excessive rebuilds in GridView during scrolling

## 1.2.0

- Android example app - migrated Android Gradle Plugin from imperative to declarative syntax.
- Resolved an issue where `dragStartDelay` was not working correctly when set to 0, to enable
  instant drag in vertical scroll direction.

## 1.1.6

### Improvements

- Update documentation
- Refactor code

## 1.1.5

### Improvements

- Add `lockedItems` to make items locked and non-draggable.

### Bug Fixes

- Fix issue with `nonDraggableItems` for different instances of the list.

## 1.1.4

### Improvements

- Add swap animation when changing the order of items in the list
- Add 'enableSwap' to enable/disable swap animation
- Add 'nonDraggableItems' to make items non-draggable and enable/disable reordering
- Add `dragStartDelay` to delay the start of the drag gesture
- Deprecate 'longPressDrag' in favor of `dragStartDelay`
- Update Example App

## 1.1.3

### Bug fixes

- Fix flicker/jump issue while reordering different sized items in the list

## 1.1.2

### Enhancement

- Update readme

## 1.1.1

### Enhancement

- Improve example app

## 1.1.0

### Enhancement

- Fix shrinkwrap support

## 1.0.9

### Enhancement

- Minor changes

## 1.0.8

### Enhancements

- Add `isItemSame` callback to compare two items to determine if two items are the same. It should
  return true if the two compared items are identical.
- Add `shrinkWrap` property to allow the widget to size itself to the size of its children in the
  main axis direction.

## 1.0.7

### Bug Fixes

- List Will Not Animate When New Item Is Added to the End of the List

### Enhancement

- Allow Disabling Long Press to Start Reorder Gesture

## 1.0.6

### Bug Fixes

- Add equality check in example app to prevent animation on update of item in list.

## 1.0.5

### Bug Fixes

- Fix `onReorderEnd` callback not being called after reordering is completed.

## 1.0.4

### Bug Fixes

- Fix blink issue

### Enhancements

- Add support of Drag Handler for `TargetPlatformVariant.desktop`
