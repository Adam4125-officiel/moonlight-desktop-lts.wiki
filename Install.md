# Install

## Requirements

- Windows 10 or later, **64-bit**
- A gaming PC with Apollo LTS, Apollo or Sunshine (see [Pairing and first stream](Pairing-and-First-Stream))

## Download

Get the files from the [Releases page](https://github.com/Adam4125-officiel/moonlight-desktop-lts/releases) of this
project.

**Choose `1.0.0`, the recommended version.** Versions with `-rc` in their name are test versions.

| File | What it is |
|---|---|
| `MoonlightDesktopLTS-Setup-<version>.exe` | Installer. Works on x64 and ARM64 PCs. **Choose this if you are not sure.** |
| `MoonlightDesktopLTS-Portable-x64-<version>.zip` | Portable version for x64 PCs (most PCs, with an Intel or AMD processor) |
| `MoonlightDesktopLTS-Portable-arm64-<version>.zip` | Portable version for ARM64 PCs |
| `SHA256SUMS.txt` | Used to check your download |

To see which kind of PC you have, open Windows **Settings > System > About** and read **System type**.

The installer version can update itself. The portable version cannot (see [Updating](Updating#portable-version)).

## The "unknown publisher" warning

Windows may show **Windows protected your PC** when you start the installer. It also shows **Unknown publisher** when it
asks for administrator rights.

This is because the files are **not signed with a Windows code signing certificate**. Windows cannot tell who made them.

To continue:

1. Check that you downloaded the file from this project's Releases page.
2. [Check the download](#check-your-download).
3. On **Windows protected your PC**, click **More info**, then **Run anyway**.

If Windows blocks the file with no way to continue, see
[Smart App Control](Troubleshooting#smart-app-control).

## Check your download

1. Download `SHA256SUMS.txt` and your file into the same folder.
2. Open that folder in File Explorer. Click the address bar, type `powershell` and press Enter.
3. Paste these two lines. Change the file name in the first line to the name of your file.

```powershell
$file = "MoonlightDesktopLTS-Setup-<version>.exe"
(Get-Content SHA256SUMS.txt | Select-String -SimpleMatch $file).Line.StartsWith((Get-FileHash $file).Hash.ToLower())
```

`True` means the file matches. `False`, or an error, means it does not match or a name is wrong. Do not run the file.
Download it again.

This checks that the file is the one listed on the release page. It does not replace a publisher signature.

## Install with the installer

1. Run `MoonlightDesktopLTS-Setup-<version>.exe`.
2. Tick **I agree to the license terms and conditions**.
3. Optional: click **Options** to choose the folder (**Browse**) and whether to **Add desktop shortcut**. Click **OK**.
4. Click **Install** and accept the administrator prompt.

The default folder is `Moonlight Desktop LTS` inside `Program Files`. Updates keep the folder you chose.

Keep your Internet connection on: the installer may need to download a Microsoft Visual C++ component.

## Use the portable version

1. Extract the zip to a folder you can write to, for example in your Documents. Do not use `Program Files`.
2. Open the folder and run `Moonlight.exe`.

Settings, pairings and logs are stored in that folder. If you make a shortcut, keep its **Start in** folder set to the
app's folder.

## Next to official Moonlight

You can keep official Moonlight. This app has its own folder, settings and pairings. So you must **pair your gaming PC
again** in this app. See [Pairing and first stream](Pairing-and-First-Stream).

In Windows, look for the name **Moonlight Desktop LTS**.

## Uninstall

**Installer version:** open Windows **Settings > Apps > Installed apps**
(on Windows 10: **Apps & features**), find **Moonlight Desktop LTS** and choose
**Uninstall**.

This also removes **this app's settings and pairings**. It does not remove official Moonlight's. Old log files stay in
your temporary folder. Shared Microsoft components that the installer added stay too.

**Portable version:** close the app and delete its folder. This deletes its settings and pairings.
