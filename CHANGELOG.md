# Changelog

All notable changes to MapLayr for Android are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.136]

### Changed

- No changes to the SDK itself: this release only changes how MapLayr for Android is built and released.

## [0.0.135]

### Fixed

- Fixed a `MapView` lifecycle issue.

## [0.0.134]

### Changed

- No changes to the SDK itself: this release only changes how MapLayr for Android is built and released.

## [0.0.133]

### Changed

- No changes to the SDK itself: this release only changes how MapLayr for Android is built and released.

## [0.0.132]

### Added

- 3D models can now have levels of detail in the map bundle. The map draws the level of detail that suits the zoom.

### Changed

- MapLayr is published to the Maven repository at `https://cdn.attractions.io/frameworks/maplayr-android` instead of GitHub Packages, so a build no longer needs a GitHub token. Replace the `maven.pkg.github.com` repository in your Gradle settings with this URL and remove its credentials.
- The `MapView.parentScrollView` property is now typed as `ViewParent` rather than `ScrollView`, so any scrolling parent — including a `NestedScrollView` — can be provided to ensure map gestures work correctly when the map view is nested inside it.
- `BeaconIdentifier` has moved from `io.attractions.positioning.bluetooth` to `io.attractions.bluetooth.beacon`.
- Improved 3D map drawing performance.

## [0.0.131]

### Fixed

- Fixed textured 3D models drawing with the wrong colours when the map stores their texture coordinates as normalised integers.

## [0.0.130]

### Added

- Added `Map.createRoute`, which creates a route that updates as its locations or the map change, with or without a `MapView`.
- Added `Map.mapVersionResult`, the map's current version or why there isn't one.
- Added `CameraTarget.Route` and `MapView.moveCamera(route:)`, which fit the camera to a route.
- Added `MapView.addShape` and `MapView.removeShape`.

### Changed

- `Shape.path` is now a `LiveData<Path?>`, which the shape follows as it changes.
- `Map.Managed.downloadResultLiveData` has been renamed to `downloadResult`, and `MapView.cameraTargetLiveData` to `cameraTarget`.
- `PathNetwork.calculateDirections` has been renamed to `calculateRoute`, and now returns why there's no route instead of `null`. It also skips a destination that can't be joined to the paths, where it used to return no route.
- Added `cancelAll` to `LifecycleOwner`, which cancels every observation the owner holds. Your own `LifecycleOwner` classes must implement it.
- `LifecycleOwnerImpl()` has been replaced by the `LifecycleOwner()` function.

### Removed

- Removed `Map.mapContextLiveData`. Use `mapVersionResult` instead.
- Removed `MapView.mapContextLiveData` and `MapView.downloadResultLiveData`. Use `mapVersionResult` on the `Map` you set on the view, and `downloadResult` on a `Map.Managed`, instead.
- `MapView` is no longer a `LifecycleOwner`. Observe with your own `LifecycleOwner()`, kept for as long as you observe.
- Removed `MapView.shapes`. Use `addShape` and `removeShape` instead.
- Removed `Journey`, `AnimatingRoute`, `AnimatingShapedRoute`, `CameraTarget.Journey`, `MapView.moveCamera(journey:)`, `MapView.addJourney`, `MapView.removeJourney` and `MapView.removeAllJourneys`. Use `Map.createRoute`, shapes and `CameraTarget.Route` instead.

### Fixed

- `CameraTarget.LocationId` now follows its location without a `LocationMarker` for it.
- Cancelling an observation of a flattened `LiveData` now also stops observing the inner `LiveData`, so a cancelled route stops recalculating.
- Cancelling an observation a second time no longer stops a `LiveData` from caching its value for its other observers.

## [0.0.129]

### Added

- Maps can now display 3D models included in the map bundle.

### Changed

- MapLayr now requires OpenGL ES 3.0.
- Improved routing performance.

### Fixed

- Fixed a crash that could occur when a `MapView` inside Jetpack Compose was touched with some fingers on the `MapView` and others outside it.

## [0.0.118]

### Added

- Added the `elementStableId` function to `CoordinateAnnotationLayer.Adapter` for identifying an annotation across data refreshes. When provided, `CoordinateAnnotationLayer.replace()` rebinds matching annotations in place rather than unmounting and remounting them, preserving selection state.

### Fixed

- Fixed the default journey route stroke colour being fully transparent, causing the route to be invisible.

### Changed

- The type that parameterises the `CoordinateAnnotationLayer` must be non-null.

## [0.0.116]

### Fixed

- Fixed a crash that could occur when the user interacted with the `MapView` whilst the `Map` was downloading.

## [0.0.114]

### Changed

- Improvements to the beacon based indoor positioning algorithm.

## [0.0.113]

### Added

- Added the extension function `MapPoint.containingTileIndex()` function.

## [0.0.112]

### Added

- Added `PositionAndHeadingLocationId` which accepts a `LocationId` used for positioning the user and another for orienting the user.
- Added `InterceptingLocationId` which accepts a `LocationId` and interceptor function for modifying the `LocationResponse` of the `LocationId` input provided.

### Changed

- Improvements to the beacon based indoor positioning algorithm.
- The `MapPoint` class has moved from the package `io.attractions.maplayr.model.coordinate` to package `io.attractions.positioning.model.coordinate.mappoint`.
- The `MapProjection` class has moved from the package `io.attractions.maplayr.model.coordinate.projection` to package `io.attractions.positioning.model.coordinate.projection`.

## [0.0.109]

### Changed

- The default camera elevation has been adjusted so that the entire map bounds are now visible.

## [0.0.108]

### Added

- Added the `MapView.setMapVersionContext()` API to allow setting a `MapVersionContext` directly on the map view as an alternative to `setMap()`. This can be used with `MapVersionContext` obtained from `Map.Managed.mapContextLiveData`

## [0.0.107]

### Added

- Added the `MapView.computeSmallestCircle()` API for computing the smallest enclosing circle from a list of `MapPoint` objects.

### Removed

- Removed the `EnclosingCircle.computeSmallestCircle()` API. The same APIs should be used on a `MapView` instance.

## [0.0.106]

### Added

- Added the `EnclosingCircle.computeSmallestCircle()` API for computing the smallest enclosing circle from a list of `MapPoint` or `GeographicCoordinate` objects.

### Fixed

- Improved the camera unlocking mechanism in multi-level map scenarios.

## [0.0.104]

### Changed

- Improvements to the beacon based indoor positioning algorithm.

## [0.0.103]

### Fixed

- In a multi-level map annotations that aren't visible can no longer be selected.

## [0.0.102]

### Added

- Added the `GlobalLocationManager.getLocationLiveData()` API to access location updates for a given LocationId.

## [0.0.101]

### Fixed

- Fixed a crash that could occur when the app attempted to render with an invalid surface.

## [0.0.98]

### Fixed

- Fixed an issue where under certain circumstances transparent building map tiles would incorrectly display as opaque with the map's background colour.

## [0.0.93]

### Fixed

- Fix for incorrect visibility of annotations when changing the displayed level of a building.

## [0.0.92]

### Changed

- The `showLevel` function on a `MapView` now accepts a `levelId: LevelId` parameter as opposed to `building: Building` and `level: Level` parameters.
- The `DestinationProvider` class now accepts a `levelId: LevelId?` parameter instead of a `levelId: Level?` parameter. The default value of this parameter is still `null` to signify the default terrain.
- The `scaleAt` function on a `MapViewFrameContext` now returns an optional float (`Float?`) as opposed to a float (`Float`) bringing it into alignment with the `scaleAt` function on a `MapView`.
- The default floor height in a multi-level map is now 5 metres as opposed to 3 metres.
- The `positionlayr-google` SDK has been renamed to `positioning-google`.

## [0.0.90]

### Added

- The installation section in the documentation now includes Kotlin build script sample code and modern Gradle repository & plugin management sample code.

### Fixed

- Kotlin build script support for the MapLayr Gradle plugin.
- MapLayr Gradle plugin can now be defined in the plugins block.

## [0.0.87]

### Fixed

- Fix for delay in applying `ColorTransformationMode` and `LightsMode`

## [0.0.86]

### Changed

- The `idString` parameter in the `Map.managed` function has been renamed to `mapId`.

## [0.0.67]

- Add `RouteOptions.attachEndpointsToAllowedPathsOnly` flag
- Add `RouteOptions.originSpurStrategy` and `RouteOptions.destinationSpurStrategy`

## [0.0.64]

Remove need to supply Android Context to Map APIs

## [0.0.62]

Add API to supply route options for simple Journey API

## [0.0.59]

- Make screenPointToMapPoint public again

## [0.0.58]

- Update visibility modifiers
- Fix for delay in applying `ColorTransformationMode` and `LightsMode`
- Add PositionLayr SDK and improve namespacing

## [0.0.51]

- Fix infinite animating locations bug
- Tile management refactor

## [0.0.43]

- Building level height defined in metres
 - Add Stationary Camera Target

## [0.0.39]

- `LabeledAnnotationIcon` image is no longer cropped if the label is hidden
 - Logic fix for the x pivot for `LabeledAnnotationIcon`
 - Fix for calling the `CoordinateAnnotationLayer.Listener` when elements are selected programmatically

## [0.0.36]

- The camera's position is now defined in map space
- The `MapProjection` defines an abstract function `geographicToMapPointDerivative` to provide the derivative of the geographic coordinate to map point function

- Add new current location API using implemented by `com.applayr:maplayr-location-google` for Google's fused location provider API.
- Add new Camera Target API.
- Add new Journey API.

## [0.0.33]

- Fix WeakHashMap crash
 - Fix coordinate systems
 - Rename `GeographicProjection` to `MapProjection`
 - Improve event reporting

## [0.0.30]

- Asynchronous downloading of Maps that are not bundled at application build time.
- Add support for MapLayr LiveData for observation of Map and Download changes.
- Remove synchronous API for accessing Map and it's properties from MapView, asynchronous APIs need to be used instead.
- Automatically update any used maps upon application start.

## [0.0.27]

- Support for texture effects
- Hide internal classes from the public API
- Parceling corrections
- Fix for animations having a duration of `Float.NaN`

## [0.0.21]

- New MapLayr Gradle Plugin
- Host MapLayr SDK and Gradle Plugin on GitHub Packages Registry

## [0.0.19]

- Make EventLayr files streamed to improve stability, corruption resilience and memory performance.
- Fix for `EGL_BAD_MATCH` crash when creating an offscreen surface if the EGLConfiguration chosen doesn't support `EGL_SURFACE_TYPE` as `EGL_PBUFFER_BIT`
- Tilting support

## [0.0.18]

- Fix for the unspecified parameters of the `moveCamera` API to retain their current values rather than using default values.
- Implementation of `span`, `spanRange`, `mapSpan` & `mapSpanRange`

## [0.0.17]

- Fix for map updating mechanism closing the zip file too early.

## [0.0.16]

- Fix for endless animations and animation stuttering.

## [0.0.15]

- `LocationMarker` no longer needs context in constructor.

## [0.0.14]

- `LocationMarker` no longer needs context in constructor.

## [0.0.13]

- Fix divide by zero in animation. 
- Fix memory leaks in observer and tile manager.

## [0.0.12]

- Add event tracking for map creation and updated.

## [0.0.11]

- Fixed a bug causing the OutlinedTextView to infinity invalidate.
- Use native draw cycles to improve rendering performance.
- Added a `glFlush()` call after textures are uploaded to ensure the GL commands are ran. Fixes an issue on Samsung S23 devices where tiles weren't always displaying

## [0.0.10]

- The `MapViewRenderThread` is created and destroyed within `surfaceCreated` and `surfaceDestroyed` respectively to solve a crash in creating shaders where Jetpack Compose tries to draw before the surface has been created

## [0.0.9]

- MapView has been rebranded to MapLayr

    `import io.attractions.mapview.data.model.*` should be replaced with `import com.applayr.maplayr.model.*`

    `import io.attractions.mapview.*` should be replaced with `import com.applayr.maplayr.*`

    `implementation (name: 'mapview-0.0.9', ext: 'aar')` should be replaced with `implementation (name: 'maplayr-0.0.9', ext: 'aar')`

    Asset directory `src/main/assets/Attractions.io/Maps` has been moved to `src/main/assets/com.applayr.maplayr/maps`
- The location marker is now drawn above the map layers including annotations.
- API key is now needed in `AndroidManifest.xml`.
```xml
<meta-data
    android:name="com.applayr.API_KEY"
    android:value="{api_key}" />
```
- API key is now needed in `build.gradle`.
```groovy
task mapBundleUpdateTask {
    doFirst {
        mapBundleUpdate("{api_key}", "{map_id}")
    }
}
```
- The map layers are now interacted solely on the main thread to fix the fatal exception when interacting with the Android view layer.
- The `onPause`/`onResume` callbacks have been removed from the map as they are no longer needed.
- The tile format used for managed maps is pulled from the map manifest file. The sample application now defaults to using `webp` tiles.

## [0.0.8]

- Bug for the `IndexOutOfBoundsException` when interacting with the Android view layer. However, `MapLayer` instances no longer receive touch input

## [0.0.7]

- Removal of fallback colour for the map background colour
- Map annotations are ordered by their y position
- A tile being set to an arbitrary colour has been removed
- The `TextureUploader` thread now waits correctly
