# Normal "switch" dialog

Should be styled like a default GNOME Shell dialog; i.e. see the Shutdown dialog.
Icon should be `system-restart-symbolic`.

```
___________________________________________________________________________
|                                                                         |
|  ICON  **Restart to Switch to NVIDIA**                                  |
|  ICON                                                                   |
|        Switching to NVIDIA graphics requires closing all open apps and  |
|        restarting your device.                                          |
|                                                                         |
|                                          `Cancel` `Restart and Switch`  |
|_________________________________________________________________________|
```

```
__________________________________________________________________________
|                                                                        |
|  ICON  **Restart to Switch to Intel**                                  |
|  ICON                                                                  |
|        Switching to Intel graphics requires closing all open apps and  |
|        restarting your device.                                         |
|                                                                        |
|                                         `Cancel` `Restart and Switch`  |
|________________________________________________________________________|
```

# If we can detect display plugging/unplugging

```
_________________________________________________________________________
|                                                                       |
|  ICON  **Switch to NVIDIA to Use External Displays**                  |
|  ICON                                                                 |
|        External displays are connected to the NVIDIA card. Switch to  |
|        NVIDIA graphics to use them.                                   |
|                                                                       |
|                            `Continue using Intel` `Switch to NVIDIA`  |
|_______________________________________________________________________|
```

# "Switching" dialog

If possible, we should pack a loading spinner into the icon position.

```
________________________________________________________________
|                                                              |
|  ICON  **Preparing to Switch to NVIDIA Graphics…**           |
|  ICON                                                        |
|        NVIDIA graphics will be enabled on the next restart.  |
|______________________________________________________________|
```

```
_______________________________________________________________
|                                                             |
|  ICON  **Preparing to Switch to Intel Graphics…**           |
|  ICON                                                       |
|        Intel graphics will be enabled on the next restart.  |
|_____________________________________________________________|
```

# Display Settings

We should display an infobar in the Display settings to let users know about the requirement of NVIDIA for external displays, plus to give them an easy way to switch from the settings:

```
_______________________________________________________________________________________________________________
|                                                                                                             |
| Using external displays requires switching to NVIDIA graphics and restarting this device `Switch to NVIDIA` |
|_____________________________________________________________________________________________________________|
```

# Picker/next reboot
```
___________________________________________
|                                         |
|  B  4:20 Remaining (76%)                |
|                                         |
|   · High Performance                    |
|                                         |
|     Balanced                            |
|                                         |
|     Battery Saver                       |
|_________________________________________|
|                                         |
|   · Intel Graphics                      |
|                                         |
|     NVIDIA Graphics                     |
|     _Enable for external displays.      | ← Show in lighter-color, possibly italic
|     Requires restart._                  |   to let the user know this will require
|_________________________________________|   restarting their device. Part of the
|                                         |   same menu item.
|     Power Settings                      |
|_________________________________________|
```

```
___________________________________________
|                                         |
|  B  4:20 Remaining (76%)                |
|                                         |
|   · High Performance                    |
|                                         |
|     Balanced                            |
|                                         |
|     Battery Saver                       |
|_________________________________________|
|                                         |
|     Intel Graphics                      |
|     _Disables external displays.        | ← Show in lighter-color, possibly italic
|     Requires restart._                  |   to let the user know this will require
|                                         |   restarting their device. Part of the
|   · NVIDIA Graphics                     |   same menu item.
|_________________________________________|
|                                         |
|     Power Settings                      |
|_________________________________________|
```

```
___________________________________________
|                                         |
|  B  4:20 Remaining (76%)                |
|                                         |
|   · High Performance                    |
|                                         |
|     Balanced                            |
|                                         |
|     Battery Saver                       |
|_________________________________________|
|                                         |
|   · Intel Graphics                      |
|                                         |
|     NVIDIA Graphics                     |
|     _Will be enabled on next restart._  | ← Show in lighter-color, possibly italic
|_________________________________________|   when a GPU has been selected, but the
|                                         |   device has not been restarted. Part of
|     Power Settings                      |   the same menu item.
|_________________________________________|
```
