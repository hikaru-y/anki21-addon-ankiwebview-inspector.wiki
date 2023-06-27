# AnkiWebView Inspector
This is an add-on for [Anki](https://apps.ankiweb.net/), which provides an inspector panel using [Qt WebEngine Developer Tools](https://doc.qt.io/qt-6/qtwebengine-debugging.html#qt-webengine-developer-tools). It is similar to *Google chrome developer tools*. It makes it easy to inspect and debug Anki's webviews.

### Note
Even without this add-on, you can debug Anki's webviews using an external *Chromium* based browser, such as *Google Chrome*. For more information, see [Writing Anki Add-ons > Debugging > Webviews](https://addon-docs.ankiweb.net/debugging.html#webviews).

### Requirements
Anki 2.1.20 or higher

### Usage
This add-on adds an item named `Inspect` to the right-click context menu in an Anki's webview (an instance of `AnkiWebView` class). Clicking on `Inspect` will launch the inspector (if it has not already been launched) and display the `Elements` tab of the inspector with the DOM tree expanded to show the right-clicked element. Note that the DOM tree may only be expanded to an ancestor element of the right-clicked element when the inspector is launched. If you click on `Inspect` while the inspector is already open, the DOM tree should expand more precisely.

- main window
    - The inspector can be docked inside the Anki main window or floated as a top-level window. It moves when the title bar is dragged. It is docked or undocked when the title bar is double-clicked.
- sub window
    - You can resize the inspector by dragging the border between the inspector and the webview.

### Changelog(AnkiWeb versions)
#### 2023-06-28
- Support add-on config help webview (thanks to [Abdo](https://github.com/abdnh))
#### 2022-04-09
- Added support for Anki 2.1.50+ (Qt6 build)
- Dropped support for Anki 2.1.19 and below
- The inspector is now shown within a sub-window, such as editor, previewer or stats
- Clicking on `Inspect` now shows the inspector with the DOM tree expanded to show the right-clicked element
#### 2019-05-03
- Renamed this add-on from "Web Developer Tools pane for Anki 2.1" to "AnkiWebView Inspector"
- Renamed the context menu item 
- Refactored code
#### 2019-03-19
- Initial Release

### Screenshots
![ankiwebview-inspector-contextmenu](https://user-images.githubusercontent.com/47855854/162489695-c82ae644-3217-4c68-89d5-e125537ec210.png)

![ankiwebview-inspector-reviewer](https://user-images.githubusercontent.com/47855854/162490661-9b1a3e27-b7d7-4762-8507-59b19e4c5432.png)

![ankiwebview-inspector-editor](https://user-images.githubusercontent.com/47855854/162490109-09d564be-d6c1-41d1-8140-2ac66d9ae4d5.png)

![ankiwebview-inspector-clayout](https://user-images.githubusercontent.com/47855854/162490610-7369b743-7f80-4a48-b76b-82d494932256.png)
