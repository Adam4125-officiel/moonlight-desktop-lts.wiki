# Apollo features: troubleshooting

First check the device's permissions on the host ([table](Apollo-Features#permissions)). Then end the stream and start
it again.

## Virtual display or scale factor has no effect

- The app was resumed. Quit it, then start it again.
- **"Your host PC doesn't support virtual displays. Your virtual display and scale factor settings will be ignored."**
  Check that the host runs Apollo on Windows.
- **"The virtual display driver on your host PC isn't ready. ..."** Restart the host. If it stays, reinstall Apollo or
  Apollo LTS with its virtual display driver.
- A physical display may not support the scaled resolution. Turn on the virtual display, or use 100%.

## Server commands

| What you see | Meaning |
|---|---|
| This device may not run server commands on the PC | Turn on **Server Command** for this device |
| The PC has no server commands | Set some up on the host |
| Could not get the server commands from the PC | Check the connection and try again |
| Command not sent, no connection | Check the connection and try again |
| Command not sent, not supported by this PC | The host does not accept it |
| Sending failed, the PC may not have got it | Check on the host before you try again |
| Nothing happens on Ctrl+Alt+Shift+R | The app does not know the host as Apollo. Check the host software |

Names show plain letters only. Accents are removed and other characters become `?`.

## One-time PIN pairing

- **"Pairing failed. The PIN or the passphrase may be wrong, or the PIN may have expired. ..."** Check both, or generate
  a new PIN.
- **"The host didn't answer in time. ..."** Check that the host is running and supports one-time PINs.
- **"This host doesn't support one-time PINs, which need Apollo. ..."** Select the PC to pair normally.

## Clipboard

- Check that **Sync clipboard text with the host** is on.
- Turn on **Clipboard Set** and **Clipboard Read** on the host. After a refusal, that direction stays off until the
  stream ends.
- Click into the stream window after copying, and switch away from it to receive.
