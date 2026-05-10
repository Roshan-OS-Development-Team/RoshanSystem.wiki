# Creating Your First Roshan OS App

This guide explains how to initialize a standard application window and integrate it into the system taskbar.

## 1. Creating the Window
To begin, import the layout managers from the Roshan OS core. Define your application by creating a class that inherits from either `WindowPackManager` or `WindowGridManager`.

```python
from gui.window import WindowPackManager, WindowGridManager

class MyFirstApp(WindowPackManager):
    def __init__(self, master):
        # Initialize the window and set the title
        # Sizing parameters can be added here optionally
        super().__init__(master, title="My First App")
```

## 2. Adding to the Taskbar
To make your application accessible from the OS interface, you must register it within `main.py`.

### Step A: Import and Instantiate
Import your app class at the top of `main.py` and create an instance within your main execution class.

```python
from MyFirstApp import MyFirstApp

# Instantiate the app
self.my_first_app = MyFirstApp(self)
```

### Step B: Create the Taskbar Button
Use the following configuration to create a button on the taskbar. This button uses a `lambda` function to call the system's `open_app` method.

```python
self.my_app_btn = ctk.CTkButton(
    self.taskbar,
    text="My App",
    width=70,
    height=70,
    border_width=0,
    bg_color="transparent",
    fg_color="transparent",
    hover_color="#343435",
    command=lambda: self.open_app(self.my_first_app)
)

# Pack the button to the left side of the taskbar
self.my_app_btn.pack(side="left")
```