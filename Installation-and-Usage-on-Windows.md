# Installation

> NOTE: This is tested with the beta version of the beatmap editor only. The non-beta version will still work for most stuff tho.

## Installing Python

The easiest way is installing Python directly from the Microsoft Store:

1. Open https://apps.microsoft.com/store/search?publisher=Python%20Software%20Foundation and select the latest version (3.11 as of September 2023)
2. Click the button to open the Store App
3. Then click the download button in window that opened
4. When done you can close the tab and the Store App

![illustration of which buttons to click](https://user-images.githubusercontent.com/3721366/196035592-bbacfbb0-e0fd-4edf-a1b9-137671b9f1d3.png)

If you are installing Python another way (ie from https://www.python.org/downloads/windows/), or already have it installed, ensure you have at least version 3.10 .

## Installing or updating this tool

1. Go to the [releases page](https://github.com/adosikas/synth_mapping_helper/releases) and download the latest `windows_helpers.zip`
2. Extract it anywhere convenient (does not matter where) and open the folder.
3. Double click `install.bat` to install the latest version of this tool and all required libraries
4. Windows now may warn you about files from untrusted sources. Feel free to open the file with a text editor to ensure it doesn't contain anything malicious, then click on "**More Info**" to show the "**Run anyway**" button.
  This should happen once for every `.bat` file.
5. A black console window will open briefly while it is downloading and installing everything
6. Double click `show_help.bat` to test that everything installed correctly. (The warning may show up again)
  A black console window will open which will detail all supported command line arguments. You may need to scroll around to read everything, or make the window larger. Alternatively you can use the footer below to look at the options on this wiki, which includes examples.

| Step 2: Extracted helpers | Step 3: Installing | Step 4: Showing help |
|---|---|---|
|[![extracted helpers](https://user-images.githubusercontent.com/3721366/196035898-0ae5546a-5bd0-4790-bc49-b100986a528e.png)](https://user-images.githubusercontent.com/3721366/196035898-0ae5546a-5bd0-4790-bc49-b100986a528e.png)|[![installation](https://user-images.githubusercontent.com/3721366/196044391-decafd91-9d49-4baa-82b0-f289b01efb13.png)](https://user-images.githubusercontent.com/3721366/196044391-decafd91-9d49-4baa-82b0-f289b01efb13.png)|[![showing help](https://user-images.githubusercontent.com/3721366/196035976-c3aa565e-611a-4baa-857d-355fa0bebff2.png)](https://user-images.githubusercontent.com/3721366/196035976-c3aa565e-611a-4baa-857d-355fa0bebff2.png)|

If you prefer the command line, you can instead just do `pip3 install --upgrade synth_mapping_helper` to install/update and `python3 -m synth_mapping_helper.cli -h` to show help. Or run the `.bat` files from the terminal.

# Basic Usage

1. Open the directory where you extracted the helpers and keep the window open
2. Open the beatmap editor and copy any rail with CTRL-C
3. Switch to the directory and **drag** the `spikify.txt` **onto** `smh.bat`. Windows will display `+ Open with smh.bat` if you are doing it correctly.  
Here is how it looks for me:  
![Screenshot of dragging a file onto `smh.bat`](https://user-images.githubusercontent.com/3721366/196037072-3ae2159f-68f6-4084-93f1-bb827d803bb9.png)

4. A black console window will flash open very briefly if everything worked correctly.  
If an error occurs the window will stay open. If you get an error you do not understand, feel free to report it by making a [new issue](https://github.com/adosikas/synth_mapping_helper/issues)
5. Switch back to the editor and paste the - now spiky - rail with CTRL-V
6. Edit the `spikify.txt` to adjust the shape and spikyness of the rail. See [here](Rail-Options#spikes) for details on `--spikes`.

# Advanced Usage

You can run `show_help.bat` or look at other pages on this wiki (currently just for [Movement](Movement-options)) to learn more about what options you can use to make your own action files or edit the existing ones.

Action files may contain multiple lines if you want to chain multiple operations together in a specific order rather than the default order:
By default, the order of operation is **fixed** and as listed on the wiki pages and the footer, ie preprocessing first, then spiral, then stacking, then postprocessing.  
If you want a different order, have the operations in multiple lines, which will be executed in-order, top-to-bottom


Feel free to share actions that you think other mappers could find useful.

In addition you could also open a terminal (or command prompt) anywhere and just run `python3 -m synth_mapping_helper.cli <options>` directly. Or make an AutoHotkey script. Or a folder of shortcuts. Whatever you like.  
You can also run actions from the terminal via `smh.bat spikify.txt`.