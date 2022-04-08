# AnkiWebView Inspector
This is an add-on for [Anki](https://apps.ankiweb.net/), which provides an inspector panel using [Qt WebEngine Developer Tools](https://doc.qt.io/qt-6/qtwebengine-debugging.html#qt-webengine-developer-tools). It is similar to *Google chrome developer tools*. It makes it easy to inspect and debug Anki's webviews.

### Requirements
Anki 2.1.20 or higher

### Usage
This add-on adds an item named <kbd>Inspect</kbd> to the right-click context menu on an Anki's webview (an instance of `AnkiWebView` class). When clicking the item, an **Inspector** panel will be shown. The panel can be docked inside the Anki main window or floated as a top-level window. It moves when the title bar is dragged. It is docked or undocked when the title bar is double-clicked.

### Screenshots
![context menu](/screenshots/screenshot_01.png)
- - -
![panel](/screenshots/screenshot_02.png)

### Note
**Without** this add-on, you can debug the webviews using an external *Chromium* based browser, such as *Google Chrome*. For more information, see [Writing Anki Add-ons](https://addon-docs.ankiweb.net/porting2.0.html#webview-changes).

# Changelog(AnkiWeb version)
### 2022-04-09
- Added support for Anki 2.1.50+ (Qt6 build)
- Dropped support for Anki 2.1.19 and below
### 2019-05-03
- Renamed this add-on from "Web Developer Tools pane for Anki 2.1" to "AnkiWebView Inspector"
- Renamed the context menu item 
- Refactored code
### 2019-03-19
- Initial Release
