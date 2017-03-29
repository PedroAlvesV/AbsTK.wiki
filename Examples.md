***
#### Big README Comparison
[![Big README Comparison](https://github.com/PedroAlvesV/AbsTK/raw/master/src/images/comparison.png)](https://github.com/PedroAlvesV/AbsTK/blob/master/src/big_image_source.lua)
```lua
local abstk = require 'abstk'

local scr = abstk.new_screen("Software Selection")

local message = "At the moment, only the core of the system is installed. You may want to install some of the softwares listed below."
scr:add_label('message', message)

scr:create_selector('installation_type', "Installation type:",
   {
      "Default",
      "Full",
      "Custom",
   }
)

local software_list = {
   {"Desktop environment", true},
   {"... GNOME", true},
   {"... XFCE", false},
   {"... KDE", false},
   {"... Cinnamon", false},
   {"... MATE", false},
   {"... LXDE", false},
   {"Web Server", false},
   {"Print Server", true},
   {"SSH Server", false},
   {"Standard System Utilities", true},
}
scr:create_checklist('software_checklist', "Choose softwares to install:", software_list)

scr:add_label('space_required', "Space required: 20.8MB")
scr:run()
```
***
#### Screen README Comparison
[![Screen README Comparison](https://github.com/PedroAlvesV/AbsTK/raw/master/src/images/examples/example1.png)](https://github.com/PedroAlvesV/AbsTK/blob/master/src/example1.lua)
```lua
local abstk = require 'abstk'
local scr = abstk.new_screen("My First AbsTK UI")
scr:add_image('logo', 'images/abstk_logo.png')
scr:add_label('hellow', "Hello, World!")
scr:add_label('msg1', "This is a minimal example to demonstrate AbsTK.")
scr:add_label('msg2', "The Screen is the main object of the toolkit. It can run as  standalone or added to a Wizard. Its routine consists on creating it (line 2), populating it (lines 3 to 7) and running it (line 8).")
scr:run()
```
***
#### Wizard README Comparison
[![Wizard README Comparison](https://github.com/PedroAlvesV/AbsTK/raw/master/src/images/examples/example2.gif)](https://github.com/PedroAlvesV/AbsTK/blob/master/src/example2.lua)
```lua
local abstk = require 'abstk'
local wizard = abstk.new_wizard("My First AbsTK Wizard")
local scr1 = abstk.new_screen("Page 1")
local scr2 = abstk.new_screen("Page 2")
local scr3 = abstk.new_screen("Page 3")
scr1:add_image('logo', 'images/abstk_logo.png')
scr1:add_label('hellow', "Hello, World!")
scr1:add_label('msg1', "This is a minimal example to demonstrate AbsTK.")
scr2:add_image('logo', 'images/abstk_logo.png')
scr2:add_label('msg2', "The Wizard is what AbsTK was firstly developed. Instead of running Screens, it insert them into an assistant-like interface. Its routine consists on creating it (line 2), creating screens (lines 3 to 5), populating the screens (lines 6 to 12), adding screens to wizard (lines 13 to 15) and running the wizard (line 16).")
scr3:add_image('logo', 'images/abstk_logo.png')
scr3:add_label('thanks_label', "Thank you <3")
wizard:add_page('page1', scr1)
wizard:add_page('page2', scr2)
wizard:add_page('page3', scr3)
wizard:run()
```