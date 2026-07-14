# Creating Your First Roshan OS App

This guide explains how to initialize a standard application window and integrate it into the system taskbar.

## 1. Creating the Window
To begin, import the layout managers from the Roshan OS core. Define your application by creating a class that inherits from `WindowPackManager`.

```python
from gui.window import WindowPackManager

class MyFirstApp(WindowPackManager):
    def __init__(self, master):
        # Initialize the window and set the title
        # Sizing parameters can be added here optionally
        # You can optionally add a window icon
        super().__init__(master, title="My First App")
```

## 2. Adding to the Taskbar
To make your application accessible from the OS interface, you must register it within `apps.json`.

To do this you must add an entry that looks something like
```json
{
    "name": "MyFirstApp",
    "module": "MyFirstApp",
    "class": "MyFirstApp",
    "taskbar_button": true,
    "startmenu_button": true,
    "icon": "MyFirstApp.png"
}
```