The Windows 10 (Universal Windows App) client for Tabris.js is currently in development. Until it is on-par with the Android and iOS clients this document will provide a temporary home for release notes and documentation. You may also want to visit the [[Progress Tracker|Windows-10-Progress-Tracker]] page or view [open issues](https://github.com/eclipsesource/tabris-js/labels/windows) related to windows support.

A "Technical Preview" version can be downloaded [from the windows store](https://www.microsoft.com/en-us/store/apps/tabrisjs/9nblggh4m014).

## General notes 
### The Developer Client

The developer client for windows is mostly identical [to those on iOS/Android](https://tabrisjs.com/documentation/latest/getting-started), with some minor differences in the preview phase:
 * No log-in required
 * No integration with tabrisjs.com
 * Only includes examples that are at least partially working on windows.
 * In addition to the edge-swipe gesture on windows mobile devices, the developer console can also be opened by pressing F12 (assuming a hardware keyboard is present) or by clicking on the small expand icon in the title bar (when running in desktop mode).
 * The developer console can be pinned, in which case it is permanently visible and increases in size to half the screen.

### Running your own apps
You can point the developer app to an URL that provides a working Tabris.js app. In case you try this feature, be aware of the following.
 * Not all Tabris.js features are yet supported in Windows. Take a look at the [[Progress Tracker|Windows-10-Progress-Tracker]].
 * Errors may occur. In many cases this is to be expected due to missing API support, but if you encounter a situation that crashes the entire app, please consider reporting it on the GitHub issue tracker [if no matching issue exists yet](https://github.com/eclipsesource/tabris-js/labels/windows).
 * *Use the latest nightly build of Tabris.js*. In your projects `package.json` replace 
   * `tabris: "<version>"` with 
   * `tabris: "https://tabrisjs.com/downloads/nightly/tabris.tgz"`.

## Release notes

### Version 0.4
* Released on October 17, 2016
* Build on Tabris.js 1.10.0
* Support for widgets:
  * `Canvas` & `CanvasContext` (Except methods `getImageData`, `createImageData` and `putImageData`) 
  * `RadioButton` 
  * `ToggleButton` 
  * `Video`
* Support for properties:
  * `Widget.backgroundImage`
  * `tabris.ui.toolbarVisible` 
  * `Button.image`
  * `TabFolder.tabBarLocation` (except `"bottom"`)
  * `TextInput.autoCorrect`
  * `TextInput.type` (only `"default"` and `"password"`)
* Support for events:
  * `Widget.touchstart`, `Widget.touchmove`, `Widget.touchend` and `Widget.touchcancel` 
  * `ScrollView.scroll`
  * `TabFolder.select`
  * `WebView.load` 
* Support for `InactivityTimer`
* New windows-only property `win_accentColors` on `tabris.ui`. Allows you to override the user accent color set in the system settings. See [[Progress Tracker|Windows-10-Progress-Tracker#win_accentcolors]] for more information.
* Copy or share console log.
* Fixed size limitation of `localStorage`
* Many small bugfixes.

### Version 0.3
* Released on May 5, 2016
* Build on Tabris.js 1.7.0
* Automatic responsive layout for Actions 
* Support `Action` property `placementPriority`
* Support windows-only `Action` property `win_symbol`
* Full support for `tabris.device`, including windows-only properties `win_keyboardPresent` and `win_primaryInput`
* Fixed `background`/`highlightOnTouch` properties on `ImageView`
* Fixed memory-leak when (re-)starting Tabris.js apps from the launcher
* Progress: [x] - 143 / [ ] - 129 / partial - 14

### Version 0.2
* Released on April 5, 2016
* Build on Tabris.js 1.7.0
* Fixed images not appearing, see [Issue 817](https://github.com/eclipsesource/tabris-js/issues/817)
* Basic support for `tabris.Action` (no sorting or responsive layouting)
* Progress: [x] - 135 / [ ] - 137 / partial - 16

### Version 0.1
* Released on March 24, 2016
* Initial Release
* Build on Tabris.js 1.7.0
* Progress: [x] - 131 / [ ] - 141 / partial - 15

