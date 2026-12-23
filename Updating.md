# Updating

## When the app checks

The app checks for a new version **each time you start it**, and **once a week** while it stays open. It does not check
during a stream. It does not check when you start it from the command line.

When there is a new version, an **update button** appears in the toolbar. Its tip says
**Update available for Moonlight: Version ...**. Nothing is downloaded or installed until you say so.

If an automatic check fails, the app says nothing. No button does not always mean you have the latest version.

## Check now

Open **Settings** and click **Check for updates**. The app says whether it is up to date, whether there is a new
version, or that the check failed. When there is a new version, the button becomes **Show update**. This also works with
the portable version. You can't check during a stream.

## Update (installer version)

1. Click the update button. A window called **Update Moonlight Desktop LTS** shows the **Installed version** and the
   **New version**.
2. Optional: click **Release notes** to read what changed.
3. Click **Update**. (**Not now** closes the window.)
4. The app downloads the update. You can click **Cancel** during the download.
5. The app shows **Checking the download...**. It checks the project's own signature. A damaged or fake file is not
   installed.
6. Windows asks for administrator rights. It shows **Unknown publisher**
   ([why](Install#the-unknown-publisher-warning)). Click **Yes**.
7. The app closes and the installer shows its progress.
8. When the installer is finished, Moonlight **starts again by itself**. If it doesn't, open it yourself.

This automatic start works for updates that you start from `1.0.0-rc.3` or later. When you update **to** `1.0.0-rc.3`
from an older version, open the app yourself once.

Your settings, pairings and install folder are kept. **Cover images are downloaded again** the next time you use the app.

If it does not work, see [Update problems](Troubleshooting#update-problems).

## Stable and RC versions

`1.0.0` is **stable** and the recommended version. A version such as `1.0.0-rc.1` is an **RC** (release candidate), a test
version. If you have an RC, the app offers you `1.0.0`.

- With a stable version, the app only offers stable versions.
- With an RC, the app offers newer RCs and stable versions.

There is no setting for this. It depends on the version you have installed.

## Portable version

The portable version does not update itself. The update button opens the release page.

1. Close the app.
2. Download the new portable zip for your PC.
3. Extract it into the same folder and replace the files. Your settings and pairings stay in the folder.

## Going back to an older version

The installer does not install an older version over a newer one. You must [uninstall](Install#uninstall) first. This
removes your settings and pairings.
