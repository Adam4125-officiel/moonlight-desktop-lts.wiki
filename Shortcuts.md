# Shortcuts

These work **while you are streaming**. Click the stream window first. For keyboard shortcuts, hold **Ctrl**,
**Alt** and **Shift**, then press the last key.

## The few that matter

| You want to | Keyboard | Controller |
|---|---|---|
| Leave the stream (**remember this one**) | **Ctrl+Alt+Shift+Q** | **Start+Select+L1+R1** |
| Free the mouse | **Ctrl+Alt+Shift+Z** | |
| Leave full screen | **Ctrl+Alt+Shift+X**, then **Ctrl+Alt+Shift+Z** if you need the mouse | |

Leaving keeps the game **running on the gaming PC** (the "host"), unless you turned on
**Quit app on host PC after ending stream** in **Settings**.

## Keyboard

### Leave

| You want to | Keys | Notes |
|---|---|---|
| Leave the stream | Ctrl+Alt+Shift+Q | The game keeps running, unless the setting above is on. |
| Close the game **and** Moonlight | Ctrl+Alt+Shift+E | Unsaved progress in the game can be lost. |

### Mouse

| You want to | Keys | Notes |
|---|---|---|
| Free the mouse, or take it back | Ctrl+Alt+Shift+Z | You can also click inside the picture to take it back. Alt+Tab and the Windows key work on this PC again. While the stream window is in front, normal typing still goes to the host. |
| Switch between game mouse and desktop mouse | Ctrl+Alt+Shift+M | Desktop mouse suits menus and the Windows desktop. Same as the setting **Optimize mouse for remote desktop instead of games**. |
| Show or hide this PC's mouse pointer | Ctrl+Alt+Shift+C | Desktop mouse only. |
| Keep the mouse inside the picture, or let it leave | Ctrl+Alt+Shift+L | Desktop mouse only. |

### Window and screen

| You want to | Keys | Notes |
|---|---|---|
| Go to full screen, or back to a window | Ctrl+Alt+Shift+X | It does not free the mouse. |
| Minimize the stream | Ctrl+Alt+Shift+D | |
| See the statistics (frame rate, delay) | Ctrl+Alt+Shift+S | Press again to hide them. |

### Typing and Windows keys

| You want to | Keys | Notes |
|---|---|---|
| Type this PC's copied text on the host | Ctrl+Alt+Shift+V | Text only. The host needs to allow your keyboard. |
| Send Alt+Tab, the Windows key and similar to the host, or keep them on this PC | Ctrl+Alt+Shift+K | Switches between "always send" and "never send". The starting choice is the setting **Capture system keyboard shortcuts**. Windows never lets an app take Ctrl+Alt+Del. |

While system keys stay on this PC, **Alt+F4** closes the stream window here.

### Server commands

| You want to | Keys | Notes |
|---|---|---|
| Run a command set up on the host | Ctrl+Alt+Shift+R | Apollo or Apollo LTS only, with the **Server Command** permission. Then 1 to 9 picks, PgUp and PgDn change page, Esc closes. See [Apollo features](Apollo-Features#server-commands). |

## Controller

**Start** is the Menu or Options button. **Select** is the View, Back or Share button. **L1** and **R1** are also
called LB and RB. Press **only** the buttons listed, all together.

| You want to | Buttons | Notes |
|---|---|---|
| Leave the stream | Start+Select+L1+R1 | |
| See or hide the statistics | Select+L1+R1+X | |
| Use the controller as a mouse, or stop | Hold **Start** for about a second, then let go | Needs the setting **Enable mouse control with gamepads by holding the 'Start' button**. |
| Click the touchpad | Select+PS button | Only for PlayStation controllers whose touchpad click is not recognized. |

While the controller is a mouse:

| Control | Does |
|---|---|
| Sticks | Move the pointer |
| A | Left click |
| B | Right click |
| X | Middle click |
| L1 / R1 | Back / forward |
| D-pad | Scroll up, down, left and right |

If **Swap A/B and X/Y gamepad buttons** is on, A and B trade places, and so do X and Y. This also applies to the
shortcuts above.

## Keys the host handles

The app sends these to the host, and the **host** acts on them. This works with Apollo LTS, Apollo and Sunshine. The
host needs to allow your keyboard.

| You want to | Keys | Notes |
|---|---|---|
| See another monitor of the host | Ctrl+Alt+Shift+F1 to F12 | F1 is the first monitor, F2 the second, and so on. A number that is too high shows the last monitor. |
| Show or hide the mouse pointer in the picture | Ctrl+Alt+Shift+N | |

**Emergency stop.** Apollo LTS on Windows has an emergency shortcut, **off by default**. It works **only on the
keyboard plugged into the gaming PC**, not from your stream. Unless changed, it is Ctrl+Alt+Shift+F12. It ends the
stream and closes the game. Press it again within 5 seconds to turn all the host's monitors on.

## AZERTY and other keyboards

- Press the key with the **letter printed on it**. Q is the key that says Q.
- The app also accepts the key that sits **where that letter is on a QWERTY keyboard**, when it has no shortcut of its
  own. On AZERTY, this means:
  - Ctrl+Alt+Shift+**A** also **leaves the stream**.
  - Ctrl+Alt+Shift+**W** also frees the mouse.
  - Ctrl+Alt+Shift+**,** also switches the mouse mode.
- In the server command list, press the number keys without Shift.

## A shortcut does nothing

1. Click the stream window, then try again.
2. Hold Ctrl, Alt and Shift **first**, then press the last key.
3. Check the **Notes** column. Some need desktop mouse, a setting, an Apollo host or a permission
   ([how to give permissions](Pairing-and-First-Stream#apollo-and-apollo-lts-give-permissions)).
4. With a controller, press only the listed buttons. If the game ignores the controller, it may be in mouse mode: hold
   **Start** again.
