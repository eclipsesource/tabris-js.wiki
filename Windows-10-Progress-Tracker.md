This document tracks the progress of the Windows 10 Tabris.js client development. 

* Upcoming Windows-App Version: 2.0.0 
* Upcoming Tabris.js Version: 2.0

Table of Contents
=================
 * [Windows-only API](#windows-only-api)
 * [Existing Tabris.js API Support](#existing-tabrisjs-api-support)
 * [Other Features](#other-features)
 * [2.0 Todo](#20-todo)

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

# NavigationView
## Properties

### win_toolbarTheme
Allowed values are `"light"`, `"dark"` and `"default"`. <br/>
Initial value is `"default"`.<br/>
Same as above, but since the toolbar is not a separate widget in the tabris API, an additional property is required.

# tabris.ui

### win_accentColors
Allowed values are `null` (for system default) or an object `{light: <color>, dark: <color>, hightContrast: <color>}`
Initial value is `null`.

Overrides the system accent color for all three possible themes. All colors have to be given, even if the app only uses the dark or light theme. Colors are applied to some elements within certain widgets such as `ActivityIndicator`, `CheckBox` and `ProgressBar`.  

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
 * [ ] "foreground"
 * [ ] "background"
 * [ ] "terminate" 

## crypto

### Methods
 * [ ] getRandomValues(typedArray)

## tabris.device
 * [x] Creation

### Properties
 * [x] language
 * [x] model
 * [x] orientation
 * [x] platform
 * [x] scaleFactor
 * [x] screenHeight
 * [x] screenWidth
 * [x] version

### Events
 * [x] "change:orientation" (device, orientation, options)

## window

### Methods
 * [x] clearInterval(id)
 * [x] clearTimeout(id)
 * [x] setInterval(callback, delay)
 * [x] setInterval(callback, delay, param*)
 * [x] setTimeout(callback)
 * [x] setTimeout(callback, delay)
 * [x] setTimeout(callback, delay, param*)

## InactivityTimer
 * [x] Creation

### Properties
 * [x] delay

### Methods
 * [x] start
 * [x] cancel

### Events
 * [x] "timeout" (target)

## WebSocket
 * [ ] Creation

### Properties
 * [ ] readyState
 * [ ] protocol
 * [ ] extensions
 * [ ] binaryType

### Events
 * [ ] onopen
 * [ ] onmessage
 * [ ] onclose
 * [ ] onerror

### Methods
 * [ ] send
 * [ ] close

## XMLHttpRequest

### Methods
 * [x] open(method, url, async, username, password)
 * [x] send(data) 
 * [x] abort

### Properties
 * [x] readyState
 * [x] timeout
 * [x] response
 * [x] responseText
 * [x] status
 * [x] statusText
 * [x] withCredentials

### Events
 * [x] readystatechange
 * [x] load
 * [x] loadend
 * [x] progress
 * [x] abort
 * [x] timeout
 * [x] error

## localStorage

### Methods
 * [x] setItem(key, value)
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
 * [x] backgroundImage (:exclamation: Behaves differently - image is stretched, not tiled)
 * [x] bounds
 * [x] enabled
 * [x] font
 * [x] highlightOnTouch 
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
 * cornerRadius (will not be supported)
 * elevation (will not be supported)

### Events
 * [x] "animationend" (widget, options)
 * [x] "animationstart" (widget, options)
 * [x] "longpress" (widget, gesture)
 * [x] "pan" (widget, gesture) ( :exclamation: partial - missing event parameters)
 * [x] "pan:{direction}" (widget, gesture) ( :exclamation: partial - missing event parameters)
 * [x] "resize" (widget, bounds, options)
 * [x] "swipe:{direction}" (widget, gesture)
 * [x] "tap" (widget, gesture)
 * [x] "touchcancel" (widget, gesture)
 * [x] "touchend" (widget, gesture)
 * [x] "touchmove" (widget, gesture)
 * [x] "touchstart" (widget, gesture)

## ActivityIndicator
 * [x] Creation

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

### Events
 * [ ] "open" (widget)
 * [ ] "close" (widget)

## Action
 * [x] Creation

### Properties
 * [x] image
 * [x] placementPriority
 * [x] title

### Events
 * [x] "select" (widget)

## Button
 * [x] Creation

### Properties
 * [ ] alignment
 * [x] image
 * [x] text

### Events
 * [x] "select" (widget)

## Canvas
 * [x] Creation

### Methods
 * [x] getContext(contextType, width, height)

## CanvasContext
 * [x] Creation

### Properties
* [x] lineWidth
* [x] lineCap
* [x] lineJoin
* [x] fillStyle
* [x] strokeStyle
* [x] textAlign
* [x] textBaseline

### Methods
* [x] save
* [x] restore
* [x] beginPath
* [x] closePath
* [x] lineTo
* [x] moveTo
* [x] bezierCurveTo
* [x] quadraticCurveTo
* [x] rect
* [x] arc
* [x] scale
* [x] rotate
* [x] translate
* [x] transform
* [x] setTransform
* [x] clearRect
* [x] fillRect
* [x] strokeRect
* [x] fillText
* [x] strokeText
* [x] fill
* [x] stroke
* measureText (:exclamation: Not supported by either clients)
* getImageData (:exclamation: Doesn't work before canvas is ready. See tabris.js issue #1009)
* [x] putImageData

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
 * [ ] columnCount

### Events
 * [ ] "refresh" (widget)
 * [x] "select" (widget, item, options)

## Composite
 * [x] Creation

### Methods
 * [x] append(child, child*)
 * [x] append(collection)

## ContentView
 * [ ] Creation

## ImageView
 * [x] Creation

### Properties
 * [x] image (:exclamation: partial - width/height/scale propertis do not behave exactly the same as in iOS/Android)
 * [x] scaleMode 
 * [ ] tintColor

### Events
 * [ ] load

## NavigationView
 * [ ] Creation

...???...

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
 * [x] Creation

### Properties
 * [x] selection
 * [x] text

### Events
 * [x] "change:selection" (widget, selection, options)
 * [x] "select" (widget, selection, options)

## ScrollView
 * [x] Creation

### Properties
 * [x] direction

### Methods
 * [ ] scrollToX
 * [ ] scrollToY

### Events
 * [x] "scroll" (widget, offset) (:exclamation: partial - event is not fired for every change)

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
 * [x] Creation

### Properties
 * [x] maximum
 * [x] minimum
 * [x] selection

### Events
 * [x] "change:selection" (widget, selection, options)
 * [x] "select" (widget, selection, options)

## StatusBar
 * [ ] Creation

...???...

## Switch

### Properties
 * [x] selection

### Events
 * [x] "change:selection" (widget, selection, options)
 * [x] "select" (widget, selection, options)

## Tab
 * [x] Creation (:exclamation: partial - no styling/colors supported)

### Properties
 * [ ] badge
 * [ ] image
 * [ ] selectedImage
 * [x] title

## TabFolder
 * [x] Creation

### Methods
 * [x] append(child, child*)

### Properties
 * [ ] paging
 * [x] selection
 * [x] tabBarLocation (:exclamation: partial - bottom not supported yet)

### Events
 * [x] "change:selection" (widget, selection, options)
 * [x] "select" (widget, selection, options)

## TextInput
 * [x] Creation

### Properties
 * [ ] alignment
 * [ ] autoCapitalize
 * [x] autoCorrect
 * [ ] editable
 * [ ] keyboard
 * [x] message
 * [x] text
 * [x] type (:exclamation: partial - currently only default and password supported)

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
 * [ ] lineSpacing

## ToggleButton
 * [x] Creation

### Properties
 * [ ] alignment
 * [ ] image
 * [x] selection
 * [x] text

### Events
 * [x] "change:selection" (widget, selection, options)
 * [x] "select" (widget, selection, options)

## Video
 * [x] Creation

### Properties
 * [x] url
 * [x] controlsVisible
 * [x] autoPlay
 * [x] state
 * [x] speed
 * [x] position
 * [x] duration

### Methods
 * [x] play(speed)
 * [x] pause()
 * [x] seek(position)

### Events
 * [x] "change:state" (widget, state)

## WebView
 * [x] Creation

### Properties
 * [x] html
 * [x] url

### Events
 * [x] "load" (widget)
 * [ ] "navigate" (widget, event)
 * [ ] "download" (widget, event)
 * [ ] "message" (widget, event)

### Methods
 * [ ] postMessage(message, targetOrigin)

Other Features
==============
[Back to TOC](#table-of-contents)

 * [x] Cordova Plug-In support (:exclamation: partial - most don't work)
 * [x] Loading cordova.js from local file system when in remote mode
 * [x] Cordova build integration 
 * [x] Splash Screen Configuration (via Cordova) (:exclamation: partial - not all preferences supported)
 * [x] Store/Start-Screen Tile Configuration (via Cordova)
 * [x] Config.xml "content" preference support
 * [x] Config.xml "EnableDeveloperConsole" preference support
 * [x] Config.xml "UseStrictSSL" preference support
 * [ ] Continues Integration
 * [x] Local Build Download
 * [ ] Build Service
 * [ ] Developer App Tabris Connect integration
 * [x] Share/Copy Console Log
 * [x] Array Buffer Support

==============
[Back to TOC](#table-of-contents)

# 2.0 Todo
These are the remaining tasks to be done on the windows client for an official release based on 2.0. Remove completed tasks. 

Roughly in order of priority:

 * Support new protocol version (including ContentView, NavigationView)
 * tabris.app events support
 * CollectionView complete support
 * SearchAction support
 * TextInput type, keyboard properties support
 * Drawer events support
 * Gesture event properties support
 * ScrollView scrollToX/Y methods support
 * ImageView load event support
 * TextView complete markup support
 * TabFolder paging property support
 * tabris.app reload() support
 * background/textColor getter support
 * WebView navigate/download events
 * Remaining animation properties support (repeat, reverse, easing)
 * Revise theme transitions (NavigationView, CollectionView)

Considered optional for a public release, still in order of priority:
 + StatusBar/NavigationBar support
 * WebView messaging API support
 * TabFolder styling support (colors, images, font, barPlacement, possibly Hub/Panorma support)
 * TextInput alignment, autoCapitalize, editable properties support
 * TextView maxLines and lineSpacing properties support
 * Real baseline layouting support
 * Alternate button styling
 * ImageView tint color support
 * Button/ToggleButton alignment support
 * Revise AppBar width (like MS News app)
 * Support Page/NavigationBar image
 * Styleable NavigationBar
 * ToggleButton image support
 * Layout Bug fixes (issues #29, #59 and #62)
 * ScrollView scroll event precision fix (for parallax)
 * WebSocket support
 * Support inline Drawer
 * installPatch support 
 * crypto support
 * TabFolder scroll event
 * Full config.xml support (splash screen duration, progress ring color, etc.)

