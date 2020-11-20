## Disclaimer
This guide describes a workaround using Windows terminology, but a similar workaround can be implemented in Linux and MacOS.

## Workaround
Ajour currently only supports game flavors that are all installed under the same WoW folder.

So, using Windows paths as an example, with the `_retail_` and `_classic_` folders installed in these locations:
* C:\Program Files (x86)\World of Warcraft\\\_retail\_
* C:\Program Files (x86)\World of Warcraft\\\_classic\_

The user would configure Ajour to use this path:
C:\Program Files (x86)\World of Warcraft

However, there is a workaround to handle game flavors that are installed in different folders using the `--data` parameter and multiple instances of Ajour.

## Steps
1. Create a shortcut to the executable (right-click and select `Create shortcut`).
2. Edit the properties of the shortcut, adding this string at the end of the Target path: ` --data %appdata%\ajour2`. (instead of ajour2 you can use any other folder name). 
3. Launch Ajour using the newly edited shortcut.
4. Configure Ajour by pointing it to the folder containing the second game flavor installation.
5. Repeat steps 1-4 as many times as necessary for each separate game flavor install. Be sure to use a distinct folder name in step 2.   

And now you can use these shortcuts to launch separate instances of Ajour. Each configured to maintain a different set of game flavor and addons.