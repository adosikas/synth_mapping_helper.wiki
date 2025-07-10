# Windows .exe

## As of version v1.5.0, the releases contain a `smh-gui_{version}.exe` which should work out of the box, without installation.

Only follow the steps below if you want to tinker or want to use a custom `.py` script.

---

# Python package installation

This installs SMH for your user, such that you can run `.py` scripts that import SMH functionality (such as the [example scripts](https://github.com/adosikas/synth_mapping_helper/tree/main/example_scripts) ).

## Installing Python

The easiest way is installing Python directly from the [Microsoft Store](https://apps.microsoft.com):

1. [Search for Python](https://apps.microsoft.com/search?query=python+software+foundation&department=Apps) and select the latest version by "Python Software Foundation" ([3.13 as of July 2025](https://apps.microsoft.com/detail/9pnrbtzxmb4z))
2. Click the button to open the Store App
3. Then click the download button in window that opened
4. When done you can close the tab and the Store App

![illustration of which buttons to click](https://user-images.githubusercontent.com/3721366/196035592-bbacfbb0-e0fd-4edf-a1b9-137671b9f1d3.png)

If you are installing Python another way (ie from https://www.python.org/downloads/windows/), or already have it installed, ensure you have at least version 3.11 .

## Installing or updating

1. Go to the [releases page](https://github.com/adosikas/synth_mapping_helper/releases) and download the latest `install.bat`
2. Place it anywhere convenient (does not matter where).
3. Double click `install.bat` to install the latest version of this tool and all required libraries
4. Windows now may warn you about files from untrusted sources. Feel free to open the file with a text editor to ensure it doesn't contain anything malicious, then click on "**More Info**" to show the "**Run anyway**" button.
  This should happen once for every `.bat` file.
5. A black console window will open briefly while it is downloading and installing everything
6. Download the `smh_gui.bat` and place it anywhere convenient (does not matter where).

## Opening GUI

Just double-click the `smh_gui.bat`. Once again, the first time you will get the "untrusted source" warning (see above).

This will open a black console window showing the log (this is important if something goes wrong). Don't close this window, as it works as "server" for the GUI.

Moments later your browser should open the GUI, in a new tab.  
If you accidentally close this tab, you can visit the URL again (typically http://127.0.0.1:8080 or http://localhost:8080), while the server is still running.

If the server is not running (ie crashed, or stopped, or not yet started, the GUI may report "connection lost", or your browser may report "connection failed"). In that case, simply close the tab and re-start the server.