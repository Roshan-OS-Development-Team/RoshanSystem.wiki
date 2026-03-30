This will go over on how to create an app and give it a button on the taskbar.    
This is only for the newer Python version of Roshan OS.    

## Creating the App
To start off you want to create a new file   
import customtkinter as ctk into it and then create a new class    
`class MyNewApp(ctk.CTkToplevel):`    
`    def __init__(self, master):`    
`        super().__init__(master)`    
the super().___init__() does the same thing as root = ctk.CTkToplevel    
add `self.title("App Title")` to def __init__, This decides the app title  
add `self.geometry("widthxheight")` replace width with the window width and height with the window height  
and there you got it, you have a basic customtkinter window  
## Adding it to the taskbar
Go into taskbar.py and create a button, and a variable that equals None  
then create a function, name it anything you want, after that create and if and else statement  
`if self.app_window is None or not self.app_window.exists():`  
`            self.calculator_window = Calculator(self)`  
`        else:`  
`            self.app_window.focus()`  
After that assign the button this function and it will open the window