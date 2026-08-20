# Creating Your First Roshan OS App

This guide explains how to initialize a standard application window and integrate it into the system taskbar.

## 1. Creating the Window
To begin, import the core module of Roshan OS. Define your application by creating a class that inherits from `core.window`.

```python
import core

class MyFirstApp(core.Window):
    def __init__(self, master):
        # Initialize the window and set the title
        # Sizing parameters can be added here optionally
        # You can optionally add a window icon
        super().__init__(master, title="My First App")
```

## 2. Adding to the Taskbar or Start Menu
To make your application accessible from the OS interface, you must register it within `apps.json`.

To do this you must add an entry that looks something like
```json
"MyFirstApp": {
    "module": "MyFirstApp",
    "class_or_func": "MyFirstApp",
    "startmenu_btn": true,
    "taskbar_btn": true,
    "icon": "ICON_PATH_HERE"
}
```    
the `startmenu_btn` and the `taskbar_btn` keys are either true or false