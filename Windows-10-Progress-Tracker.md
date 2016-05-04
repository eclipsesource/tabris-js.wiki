This document tracks the progress of the Windows 10 Tabris.js client development. 

* Current Windows-App Version: 0.2.0
* Current Tabris.js Version: 1.7.0

Table of Contents
=================
 * [Windows-only API](#windows-only-api)
 * [Existing Tabris.js API Support](#existing-tabrisjs-api-support)
 * [Other Features](#other-features)

Windows-only API
================
This section documents implemented experimental API not available on the other clients. These are subject to change until the client is out of alpha development.

[Back to TOC](#table-of-contents)

# Widget
## Properties

### win_theme 
Allowed values are `"light"`, `"dark"` and `"default"`. <br/>
Initial value is `"default"`.<br/>
When set to default the theme is inherited from the parent, or in case of `tabris.ui` (which is the root element) from the OS settings.

# tabris.ui
## Properties

### win_toolbarTheme
Allowed values are `"light"`, `"dark"` and `"default"`. <br/>
Initial value is `"default"`.<br/>
Same as above, but since the toolbar is not a separate widget in the tabris API, an additional property is required.

# tabris.device
## Properties

### keyboardPresent 
Readonly.<br/>
Possible values are `true` and `false`. <br/>
Returns `true` if a hardware keyboard is present. The developer may choose to handle some user input differently in that case.

### primaryInput
Readonly.<br/>
Possible values are `"touch"` and `"mouse"`.<br/>
Returns `"touch"` on phones and in Windows 10 (PC) tablet mode, otherwise `"mouse"`. The value may change at runtime.

# Drawer
## Properties

### win_DisplayMode
Allowed values are `"overlay"`, `"compactOverlay"`. <br/>
Initial value is `"overlay"`.<br/>
The value `"overlay"` matches the android/iOs behavior. With `"compactOverlay"` the the drawer never completely closes but stays partially visible (currently 48px). More modes could be supported in the future.

### win_buttonBackground
Allows any color value.<br/>
Initial value is `null`.<br/>
Sets the background color of the button that opens the drawer.<br/>

# Action
## Properties
### win_symbol
Allows any string.<br/>
Initial value is an empty string.<br/>
This property allows to override the `Action` image with an MDL2 (the "metro" icon font) symbol. When the string is not the [name of an MDL2 symbol](https://msdn.microsoft.com/en-us/library/windows/apps/windows.ui.xaml.controls.symbol.aspx) (starting with an upper case), the image set on the action is displayed instead. Other platforms ignore the property and always show the image. 

# App
## Properties
### win_theme
// TODO



Existing Tabris.js API Support
==============================
This documents which established Tabris.js is already supported by the Windows 10 client. 

[Back to TOC](#table-of-contents)

# Non-Widget

## tabris.app
 * [x] Creation

### Methods
 * [ ] installPatch(url, callback)
 * [ ] reload()

### Events
 * [ ] "backnavigation"
 * [ ] "pause"
 * [ ] "resume"

## tabris.device
 * [x] Creation

### Properties
 * [ ] language
 * [ ] model
 * [ ] orientation
 * [x] platform
 * [ ] scaleFactor
 * [ ] screenHeight
 * [ ] screenWidth
 * [x] version

### Events
 * [ ] "change:orientation" (device, orientation, options)

## Page
 * [x] Creation

### Methods
 * [x] close()
 * [x] open()

### Properties
 * [ ] image
 * [x] title
 * [x] topLevel

### Events
 * [x] "appear" (widget)
 * [x] "disappear" (widget)

## Drawer
 * [x] Creation

### Methods
 * [x] close()
 * [x] open()

## window

### Methods
 * [x] clearInterval(id)
 * [x] clearTimeout(id)
 * [x] setInterval(callback, delay)
 * [x] setInterval(callback, delay, param*)
 * [x] setTimeout(callback)
 * [x] setTimeout(callback, delay)
 * [x] setTimeout(callback, delay, param*)

## XMLHttpRequest

### Methos
 * [x] open(method, url, async, username, password)
 * [x] send(data) (:exclamation: partial - local file loading not supported)
 * [ ] abort

### Properties
 * [x] readyState
 * [ ] timeout
 * [x] response
 * [x] responseText
 * [x] status
 * [x] statusText
 * [x] withCredentials

### Events
 * [x] readystatechange (:exclamation: partial - not triggered in all cases)
 * [x] load
 * [x] loadend
 * [x] progress (:exclamation: partial - not triggered in all cases)
 * [x] abort (:exclamation: partial - not triggered in all cases)
 * [ ] timeout
 * [ ] error

## localStorage

### Methods
 * [x] setItem(key, value) (:exclamation: partial - [store size is limited 64K total](https://github.com/eclipsesource/tabris-windows/issues/20))
 * [x] getItem(key)
 * [x] removeItem
 * [x] clear

# Widgets

## Widget 

### Methods
 * [x] animate(properties, options) (:exclamation: partial - some options not supported)
 * [x] appendTo(parent)
 * [x] dispose()

### Properties
 * [ ] background 
   * [x] set
   * [ ] get
 * [ ] backgroundImage
 * [ ] bounds
   * [ ] set
   * [x] get
 * [x] enabled
 * [x] font
 * [x] highlightOnTouch (:exclamation: partial - [not working on imageView anymore](https://github.com/eclipsesource/tabris-js/issues/817))
 * [x] layoutData (absolute left/right)
 * [x] layoutData (width/height)
 * [x] layoutData (absolute top/bottom)
 * [x] layoutData (relative left/right/top/bottom)
 * [x] layoutData (percentage left/right/top/bottom)
 * [x] layoutData (centerX/centerY)
 * [x] layoutData (baseline)  (:exclamation: partial - only align widget bottom)
 * [x] opacity
 * [x] textColor
   * [x] set
   * [ ] get
 * [x] visible
 * [ ] cornerRadius 
 * [ ] elevation

### Events
 * [x] "animationend" (widget, options)
 * [x] "animationstart" (widget, options)
 * [x] "longpress" (widget, gesture)
 * [x] "pan" (widget, gesture) ( :exclamation: partial - missing event parameters)
 * [x] "pan:{direction}" (widget, gesture) ( :exclamation: partial - missing event parameters)
 * [x] "resize" (widget, bounds, options)
 * [x] "swipe:{direction}" (widget, gesture)
 * [x] "tap" (widget, gesture)
 * [ ] "touchcancel" (widget, gesture)
 * [ ] "touchend" (widget, gesture)
 * [ ] "touchmove" (widget, gesture)
 * [ ] "touchstart" (widget, gesture)

## tabris.ui
 * [x] Creation

### Properties
 * [x] activePage
 * [x] background
 * [ ] textColor
 * [ ] toolbarVisible
 * [ ] displayMode 
 * [ ] statusBarTheme

### Events
 * [x] "change:activePage" (ui, page, options)

## ActivityIndicator
 * [x] Creation

## Action
 * [x] Creation

### Properties
 * [x] image
 * [ ] placementPriority
 * [x] title

### Events
 * [x] "select" (widget)

## Button
 * [x] Creation

### Properties
 * [ ] alignment
 * [ ] image
 * [x] text

### Events
 * [x] "select" (widget)

## Canvas
 * [ ] Creation

### Methods
 * [ ] getContext(contextType, width, height)

## CanvasContext
 * [ ] Creation

### Properties
* [ ] lineWidth
* [ ] lineCap
* [ ] lineJoin
* [ ] fillStyle
* [ ] strokeStyle
* [ ] textAlign
* [ ] textBaseline

### Methods
* [ ] save
* [ ] restore
* [ ] beginPath
* [ ] closePath
* [ ] lineTo
* [ ] moveTo
* [ ] bezierCurveTo
* [ ] quadraticCurveTo
* [ ] rect
* [ ] arc
* [ ] scale
* [ ] rotate
* [ ] translate
* [ ] transform
* [ ] setTransform
* [ ] clearRect
* [ ] fillRect
* [ ] strokeRect
* [ ] fillText
* [ ] strokeText
* [ ] fill
* [ ] stroke
* [ ] measureText

## Cell
 * [x] Creation

### Properties
 * [x] item
 * [x] itemIndex

### Events
 * [x] "change:item" (widget, item, options)
 * [x] "change:itemIndex" (widget, itemIndex, options)

## CheckBox
 * [x] Creation

### Properties
 * [x] selection
 * [x] text

### Events
 * [x] "change:selection" (widget, selection, options)
 * [x] "select" (widget, selection, options)

## CollectionView
 * [x] Creation

### Methods
 * [ ] insert(items)
 * [ ] insert(items, index)
 * [ ] refresh()
 * [ ] refresh(index)
 * [ ] remove(index)
 * [ ] remove(index, count)
 * [ ] reveal(index)

### Properties
 * [x] cellType
 * [x] initializeCell
 * [x] itemHeight
 * [x] items
 * [ ] refreshEnabled
 * [ ] refreshIndicator
 * [ ] refreshMessage

### Events
 * [ ] "refresh" (widget)
 * [x] "select" (widget, item, options)

## Composite
 * [x] Creation

### Methods
 * [x] append(child, child*)
 * [x] append(collection)

## ImageView
 * [x] Creation

### Properties
 * [x] image (:exclamation: partial - width/height/scale propertis do not behave exactly the same as in iOS/Android)
 * [x] scaleMode 

## Picker
 * [x] Creation

### Properties
 * [x] items
 * [x] selection
 * [x] selectionIndex

### Events
 * [x] "change:selection" (widget, selection, options)
 * [x] "change:selectionIndex" (widget, selectionIndex, options)
 * [x] "select" (widget, selection, options)

## ProgressBar
 * [x] Creation

### Properties
 * [x] maximum
 * [x] minimum
 * [x] selection
 * [x] state

## RadioButton
 * [ ] Creation

### Properties
 * [ ] selection
 * [ ] text

### Events
 * [ ] "change:selection" (widget, selection, options)
 * [ ] "select" (widget, selection, options)

## ScrollView
 * [x] Creation

### Properties
 * [x] direction

### Events
 * [ ] "scroll" (widget, offset)

## SearchAction
 * [ ] Creation

### Properties
 * [ ] message
 * [ ] proposals
 * [ ] text

### Events
 * [ ] "accept" (widget, text, options)
 * [ ] "input" (widget, text, options)

## Slider
 * [ ] Creation

### Properties
 * [ ] maximum
 * [ ] minimum
 * [ ] selection

### Events
 * [ ] "change:selection" (widget, selection, options)
 * [ ] "select" (widget, selection, options)

## Switch

### Properties
 * [ ] selection

### Events
 * [ ] "change:selection" (widget, selection, options)
 * [ ] "select" (widget, selection, options)

## Tab
 * [x] Creation (:exclamation: partial - no styling/colors supported)

### Properties
 * [ ] badge
 * [ ] image
 * [x] title

## TabFolder
 * [x] Creation

### Methods
 * [x] append(child, child*)

### Properties
 * [ ] paging
 * [x] selection
 * [ ] tabBarLocation

### Events
 * [ ] "change:selection" (widget, selection, options)
 * [ ] "select" (widget, selection, options)

## TextInput
 * [x] Creation

### Properties
 * [ ] alignment
 * [ ] autoCapitalize
 * [ ] autoCorrect
 * [ ] editable
 * [ ] keyboard
 * [x] message
 * [x] text
 * [ ] type

### Events
 * [x] "accept" (widget, text, options)
 * [x] "blur" (widget)
 * [x] "change:text" (widget, text, options)
 * [x] "focus" (widget)
 * [x] "input" (widget, text, options)

## TextView
 * [x] Creation

### Properties
 * [x] alignment
 * [x] markupEnabled ( :exclamation: partial - currently supports only &lt;b&gt;)
 * [ ] maxLines
 * [x] text

## ToggleButton
 * [ ] Creation

### Properties
 * [ ] alignment
 * [ ] image
 * [ ] selection
 * [ ] text

### Events
 * [ ] "change:selection" (widget, selection, options)
 * [ ] "select" (widget, selection, options)

## Video
 * [ ] Creation

### Properties
 * [ ] url

## WebView
 * [x] Creation

### Properties
 * [x] html
 * [x] url

### Events
 * [ ] "load" (widget)
 * [ ] "navigate" (widget, event)

Other Features
==============
[Back to TOC](#table-of-contents)

 * [x] Cordova Plug-In support (:exclamation: partial - most don't work)
 * [ ] Loading cordova.js from local file system when in remote mode
 * [x] Cordova build integration (:exclamation: partial - currently requires full sources)
 * [ ] Splash Screen Configuration (via Cordova)
 * [ ] Store/Start-Screen Tile Configuration (via Cordova)
 * [ ] Config.xml "content" preference support
 * [ ] Config.xml "EnableDeveloperConsole" preference support
 * [ ] Config.xml "UseStrictSSL" preference support
 * [ ] Continues Integration
 * [ ] Local Build Download
 * [ ] Build Service
 * [ ] Developer App Tabris Connect integration
 * [ ] Share/Copy Console Log
 * [ ] Array Buffer Support