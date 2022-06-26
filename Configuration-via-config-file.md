## Section "general"
The general section defines layout independent behaviour such as when to emulate gamepad inputs or how to determine if emulation should be performed.

### "mode"
Use mode to specify the mode of operation. `whitelist` will only enable SWICD emulation if a whitelisted process is running. `blacklist` will prevent SWICD emulation if a blacklisted process is running. Default is `blacklist`.

### "blacklist"
Use blacklist to prevent SWICD from emulating input if a process with the same executable name is running. The mode must be set to blacklist or combined, if not this setting is ignored.

Example:
`blacklist=steam.exe` (This will prevent SWICD from emulating input if steam is running)

### "whitelist"
Use whitelist to prevent SWICD from emulating input unless a process with the same executable name is running. The mode must be set to whitelist or combined, if not this setting is ignored.

Example:
`whitelist=speed.exe` (This will enable emulation of input if the executable speed.exe is running)

### "combined"
This mode uses both a blacklist and a whitelist.  

## Section "actions"
The actions section is used to assign button presses to specific actions. Actions execute regardless of any emulation in progress.

### "OpenWindowsGameBar"
This action will emulate a WIN+G keypress to bring up the windows game bar. Enabled by default. Currently for this to work, the driver executable must be executed manually by the user. Stop the service before.

## Section "buttons"
Use the section "buttons" to customize your button mappings. Button mapping is defined as follows:

`[HardwareButton]=[EmulatedButton]`

For a list of available buttons, see [Available axes and buttons](https://github.com/mKenfenheuer/steam-deck-windows-usermode-driver/wiki/Available-axes-and-buttons).

To customize a button layout for a specific game, add the executable as an agument to the section as below:

`[buttons,speed.exe]` (Custom button layout for the executable speed.exe)

## Section "axes"
Use the section "axes" to customize your axis mappings. Axis mapping is defined as follows:

`[HardwareAxis]=[EmulatedAxis][,activate=ButtonActivator(HardwareButton)][,inverted=true/false]`

Examples:

`LeftStickX=LeftStickX,activate=BtnLStickTouch` (Only map LeftStickX Axis if BtnLStickTouch is pressed)

`LeftStickX=LeftStickX,inverted=true` (Map LeftStickX Axis inverted)

`LeftPadX=LeftStickX,inverted=true` (Map LeftPadX to LeftStickX Axis inverted)

For a list of available axes, see [Available axes and buttons](https://github.com/mKenfenheuer/steam-deck-windows-usermode-driver/wiki/Available-axes-and-buttons).

To customize an axis layout for a specific game, add the executable as an agument to the section as below:

`[axes,speed.exe]` (Custom button layout for the executable speed.exe)


## Example config

```
# the general section defines layout independent behaviour such as
# when to emulate gamepad inputs or how to determine if emulation should
# be performed.
[general]
# use blacklist to prevent SWICD from emulating input if a process with the same executable name is running.
# mode must be set to blacklist, if not this setting is ignored
#
#  blacklist=steam.exe

# use whitelist to enable SWICD only if a process with the same executable name is running. 
# mode must be set to whitelist, if not this setting is ignored
#
#  whitelist=BurnoutParadise.exe

# use mode to specify the mode of operation. 
# whitelist will only enable SWICD emulation if a whitelisted process is running.
# blacklist will prevent SWICD emulation if a blacklisted process is running.
#
# DEFAULT: blacklist
#
#  mode=blacklist


# the actions section is used to assign button presses to specific actions.
# actions execute regardless of any emulation in progress.
[actions]
#  OpenWindowsGameBar=BtnSteam

# use the section "buttons" to customize your global button mappings.
# button mapping is defined as follows:
# 
#  [HardwareButton]=[EmulatedButton]
#
[buttons]
BtnX=BtnX
BtnY=BtnY
BtnA=BtnA
BtnB=BtnB
BtnMenu=BtnStart
BtnOptions=BtnBack
BtnSteam=BtnStart
BtnQuickAccess=None
BtnDpadUp=BtnDpadUp
BtnDpadLeft=BtnDpadUp
BtnDpadRight=BtnDpadRight
BtnDpadDown=BtnDpadDown
BtnL1=BtnLB
BtnR1=BtnRB
BtnL2=None
BtnR2=None
BtnL4=BtnA
BtnR4=BtnB
BtnL5=BtnX
BtnR5=BtnY
BtnRPadPress=BtnRS
BtnLPadPress=BtnLS
BtnRPadTouch=None
BtnLPadTouch=None
BtnRStickPress=BtnRS
BtnLStickPress=BtnLS
BtnRStickTouch=None
BtnLStickTouch=None

# use the section "profile" to tweak controller behaviour depending on the executable.
[profile]
DisableLizardMode=false

# use the section "profile" to tweak controller behaviour depending on the executable.
[profile,speed.exe]
DisableLizardMode=true

# use the section "buttons" in combination with an executable name to customize your button mappings per executable.
# button mapping is defined as follows:
# 
#  [HardwareButton]=[EmulatedButton]
#
[buttons,speed.exe]
BtnX=BtnX
BtnY=BtnY
BtnA=BtnA
BtnB=BtnB
BtnMenu=BtnStart
BtnOptions=BtnBack
BtnSteam=BtnStart
BtnQuickAccess=None
BtnDpadUp=BtnDpadUp
BtnDpadLeft=BtnDpadUp
BtnDpadRight=BtnDpadRight
BtnDpadDown=BtnDpadDown
BtnL1=BtnLB
BtnR1=BtnRB
BtnL2=None
BtnR2=None
BtnL4=BtnA
BtnR4=BtnB
BtnL5=BtnX
BtnR5=BtnY
BtnRPadPress=BtnRS
BtnLPadPress=BtnLS
BtnRPadTouch=None
BtnLPadTouch=None
BtnRStickPress=BtnRS
BtnLStickPress=BtnLS
BtnRStickTouch=None
BtnLStickTouch=None

# use the section "axis" to customize your global axes mappings.
# emulation of an axis can be restricted by a button activation 
# e.g. only apply hardware axis RightStickX to emulated axis RightStickX if right stick is touched:
#
#  RightStickX=RightStickX,activate=BtnRStickTouch
#
# axis mapping is defined as follows:
# 
#  [HardwareAxis]=[EmulatedAxis][,activate=ButtonActivator][,inverted=true/false]
#
[axes]
LeftStickX=LeftStickX,activate=BtnLStickTouch
LeftStickY=LeftStickY,activate=BtnLStickTouch
RightStickX=RightStickX,activate=BtnRStickTouch
RightStickY=RightStickY,activate=BtnRStickTouch
LeftPadX=LeftStickX,activate=BtnLPadTouch
LeftPadY=LeftStickY,activate=BtnLPadTouch
RightPadX=RightStickX,activate=BtnRPadTouch
RightPadY=RightStickY,activate=BtnRPadTouch
RightPadPressure=None
LeftPadPressure=None
L2=LT
R2=RT
GyroAccelX=None
GyroAccelY=None
GyroAccelZ=None
GyroRoll=None
GyroPitch=None
GyroYaw=None

#use the section "axis" in combination with an executable name to customize your button mappings per executable.
# emulation of an axis can be restricted by a button activation 
# e.g. only apply hardware axis RightStickX to emulated axis RightStickX if right stick is touched:
#
#  RightStickX=RightStickX,activate=BtnRStickTouch
#
# axis mapping is defined as follows:
# 
#  [HardwareAxis]=[EmulatedAxis][,activate=ButtonActivator][,inverted=true/false]
#
[axes,speed.exe]
LeftStickX=LeftStickX,activate=BtnLStickTouch
LeftStickY=LeftStickY,activate=BtnLStickTouch
RightStickX=RightStickX,activate=BtnRStickTouch
RightStickY=RightStickY,activate=BtnRStickTouch
LeftPadX=LeftStickX,activate=BtnLPadTouch
LeftPadY=LeftStickY,activate=BtnLPadTouch
RightPadX=RightStickX,activate=BtnRPadTouch
RightPadY=RightStickY,activate=BtnRPadTouch
RightPadPressure=None
LeftPadPressure=None
L2=LT
R2=RT
GyroAccelX=None
GyroAccelY=None
GyroAccelZ=None
GyroRoll=None
GyroPitch=None
GyroYaw=None
```
