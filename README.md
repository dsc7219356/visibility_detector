# VisibilityDetector

Fork of [google/flutter.widgets](https://github.com/google/flutter.widgets/tree/master/packages/visibility_detector)
with the changes listed under [Fork changes](#fork-changes). Same public API.

A `VisibilityDetector` widget wraps an existing Flutter widget and fires a
callback when the widget's visibility changes. (It actually reports when the
visibility of the `VisibilityDetector` itself changes, and its visibility is
expected to be identical to that of its child.)

Callbacks are not fired immediately on visibility changes.  Instead, callbacks
are deferred and coalesced such that the callback for each `VisibilityDetector`
will be invoked at most once per `VisibilityDetectorController.updateInterval`
(unless forced by `VisibilityDetectorController.notifyNow()`).  Callbacks for
*all* `VisibilityDetector` widgets are fired together synchronously between
frames.

`VisibilityDetectorController.notifyNow()` may be used to force triggering
pending visibility callbacks; this might be desirable just prior to tearing down
the widget tree (such as when switching views or when exiting the application).

For more details, see the documentation to the `VisibilityDetector`,
`VisibilityInfo`, and `VisibilityDetectorController` classes.


## Example usage

```dart
@override
Widget build(BuildContext context) {
  return VisibilityDetector(
    key: Key('my-widget-key'),
    onVisibilityChanged: (visibilityInfo) {
      var visiblePercentage = visibilityInfo.visibleFraction * 100;
      debugPrint(
          'Widget ${visibilityInfo.key} is ${visiblePercentage}% visible');
    },
    child: someOtherWidget,
  );
}
```

See the `example/` directory for a sample application.  To build it, first
create the default Flutter project files:

```shell
cd example
flutter create .
```
and then it can be run with `flutter run`.


## Widget tests

Widget tests that use `VisibilityDetector`s usually should set:

```dart
VisibilityDetectorController.instance.updateInterval = Duration.zero;
```

This will have two effects:

1. Visibility changes will be reported immediately, which can be less surprising
   for automated tests.

2. It avoids the following assertion when tearing down the widget tree:

   > The following assertion was thrown running a test: \
   > A Timer is still pending even after the widget tree was disposed.

   See https://github.com/flutter/flutter/issues/24166 for details.

If setting `updateInterval = Duration.zero` is undesirable, to address each of
the corresponding issues above, tests alternatively can:

1. Wait sufficiently long for callbacks to fire:

   ```dart
   await tester.pump(VisibilityDetectorController.instance.updateInterval);
   ```

2. Avoid the "Timer is still pending..." assertion by explicitly destroying the
   widget tree before the test completes:

   ```dart
   await tester.pumpWidget(Placeholder());
   ```

See `test/widget_test.dart` for examples.


## Known limitations

* `VisibilityDetector` considers only its bounding box.  It does not take
  widget opacity into account.

* The reported `visibleFraction` might not account for overlapping widgets that
  obscure the `VisbilityDetector`.


## Fork changes

Based on `visibility_detector` 0.4.0+2 from google/flutter.widgets. The public
API is unchanged; only the render-object internals differ.

* **No allocation on the paint/composition hot path.** `paint()` still
  re-registers its composition callback every paint (that is what keeps the
  signal alive when a repaint-boundary layer is replaced), but it now reuses a
  pooled callback closure and a small mutable shell instead of allocating a
  fresh closure and a `this`-capturing target each time. Pending updates are a
  reused `_ScheduledVisibilityUpdate` object keyed by layer instead of a new
  closure per composition event.

* **Dead layer trees no longer retain the detector.** `detach()` severs the
  pooled shell's back-reference to the render object, so a layer tree that is
  dropped mid-transition (keep-alive lists, route pops) cannot pin the render
  object and its element subtree. The next `paint()` re-registers normally.
  Without this, a scene with many detectors kept roughly 2 MB alive per
  push/pop round in one measured app.

* **`VisibilityDetectorController.forget(key)` is still the way to force a
  re-fire** after a route pop; the fork does not change callback timing or
  dedup semantics.
