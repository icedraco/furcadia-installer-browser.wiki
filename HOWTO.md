# Using FIB
When you first open the program, you will be presented with the main window, waiting for you to load a Furcadia installer by clicking _"Open Installer"_ or simply dragging the EXE file onto the window.
![](images/HOWTO_furc-to-fib.png)
Once the installer data is loaded, you will see a list of all the files within, and will be able to perform all the operations the program supports:
* To sort the list by a specific column, click on the column header (i.e. clicking the _"Filename"_ column header will sort the list by file name as they're written in the column).
* To open a file, simply double-click it in the list, or right-click it and select _"Open"_ in the context menu.
* Extracting files:
	* To extract specific files from the list, select them by clicking the first entry and dragging your mouse up or down, or use **{"CTRL+Click"}**/**{"SHIFT+Click"}**. When done, right-click one of the selected items and pick the _"Extract"_ option.
	* To extract all the files in the install package, click the _"Extract All"_ button above the list.
* Validating file integrity:
	* To check integrity of specific files, select them in the list, right-click on one of the selected items and pick _"Validate CRC32"_ in the context menu.
	* To check integrity of all the files, click the _"CRC Test"_ button above the list.
* To compare the current installer against another one, click the _"Compare To"_ button.
* To get the list of files as formatted text, click the _"Report"_ button.
* To load a different installer, simply drag it into the window, or use the _"Open Installer"_ button. The window will discard the old information and load data from the installer you specified.
![](images/HOWTO_extract-context-menu.png)

## Program Windows
This section will describe in more detail what each window does and what all the controls on it mean.

### Main Window
![](images/HOWTO_win-main.png)
This is the window that you first get when you start the application. Until you load an installer file into it, most of its controls will be disabled.

* **"Open Installer" Button** - Used to load data from a Furcadia installer into the program. Dragging the installer onto the window is another method to do so.
* **"Extract All" Button** - Used to extract all the files in the list to a specific location. Variables like _%USERDATA%_ or _$INSTALLDIR$_ become regular folders in the target destination. To extract only the selected files, select them, right-click on one of the selected items and pick the _"Extract"_ option.
* **"Compare To" Button** - Used to compare the currently loaded installer to another installer. If the installers differ in content, the _"Compare Installers"_ window will open with the details on the difference. If the content is identical, you get a simple dialog saying so.
* **"CRC Test" Button** - Used to perform an integrity check against all the files within the installer. The results of the check will be visible in the _"CRC Test"_ column of the list. To check the integrity only for specific files, select them, right-click on one of the selected items and pick the _"Validate CRC32"_ option.
* **"Report" Button** - Pops up a Report window with the information displayed as formatted text. You can edit the text, copy/paste it elsewhere, or save it as a text file.
* **"Exit" Button** - Does the same thing as the _"X"_ button on the title bar - closes the application.
* **Current Installer Name** - Filename of the currently loaded installer.
* **Column Headers** - Shows you what is what and allows you to re-sort the list.
    * **Filename** - Full filename of each file stored in the installer.
    * **Size (Compressed)** - Size of each file in its compressed (BZip2) form. When extracted, these files will be bigger.
    * **CRC32** - CRC32 checksum of each file, used for integrity checks.
    * **CRC Test** - Status of an integrity check ran against each file (PASS/FAIL).
* **Status Bar** - Displays the application status.
* **Filename Cell** - Displays the filename, allows for individual file selection (click&drag, CTRL+Click, SHIFT+Click) and operations against just the selected items.
* **File Size Cell** - Displays the file size in bytes. The size represents the file in its compressed state.
* **CRC32 Cell** - A 32-bit checksum of the data in its decompressed state.
* **CRC Test Cell** - Shows integrity check result (PASS/FAIL) or nothing if none taken yet.


### Compare Installers Window
![](images/HOWTO_win-compare.png)
The comparison window lets you see the difference between the content of two Furcadia installers: which files are the same in both, which exist in both, but the content differs, and which files are unique to that specific installer. The left panel always represents the installer you have loaded into the program. The right panel represents the installer that you want to compare against (the one you loaded by pressing the "Compare To" button).

* **Display Filters** - Three check-boxes you can toggle to display certain files or ignore them:
    * **Identical** - Files that exist in both installers and are identical to each other.
    * **Different** - Files that exist in both installers, yet are different.
    *  **Unique** - Files that only exist in one of the installers.
* **Split Panel View** - Contains the two lists of files - the left panel represents an installer you loaded to the application and the right panel represents the installer you wanted to compare against.
* **"Report" Button** - Opens the _"Report"_ window with the details in a formatted text form which can be copy/pasted elsewhere or saved to disk.
* **"Extract" Button** - Extracts the files in both lists, each to its own folder with the installer's name. The Extract feature here differs from the main window in your ability to extract data from two installers at once rather than one of them. With the filters, you can extract only the different files to compare them more in detail with another tool.
* **"Close" Button** - Self-explandatory. If an extraction is taking place, this button will abort the procedure and return to the main window.


### Report Window
![](images/HOWTO_win-report.png)
The report window is a simple text window that presents you with a text version of the reports you see in the other windows. You can edit the text in-place to add personal notes or remove unnecessary data from it, then either copy/paste it to another window, or click _"Save As"_ and save the data in the box as a text file. These features help pass this information without the need to exchange screenshots of lists that would never fit inside them.

