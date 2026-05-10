# Creating your first app
This goes over how to make the app window and adding it to the taskbar

## Creating the Window
To create your first app in Roshan OS your first line of code should be     
`from gui.window import WindowPackManger, WindowGridManager`

after this you should create a class and inherit from the window manager you chose to use  
`class MyFirstApp(WindowPackManger):`  
`    def __init__(self, master):`  
`         super().__init__(master, title="My First App") ` // Keep in mind sizing is optional  

## Adding it to the taskbar
Import your app at the top of main.py
`from MyFirstApp import MyFirstApp`    
    
create an instance of the class by doing
`self.myfirstapp = MyFirstApp(self)`    
now it is time to create a button for it by doing
`self.myfirstappbtn = ctk.CTkButton(`    
`            self.taskbar,`  
`            border_width=0,`  
`            width=70,`  
`            height=70,`  
`            hover_color="#343435",`  
`            text="Image Viewer",`  
`            bg_color="transparent",`  
`            fg_color="transparent",`  
`            command=lambda: self.open_app(self.myfirstapp),`  
`        )`  
`        self.myfirstappbtn.pack(side="left")`  


