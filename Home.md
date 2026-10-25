# Welcome to the bramble wiki!

Bramble is a simple, lightweight word processor for writerdecks that is written in python.


## Newest Update:
 - Fixed a bug in the textwrapping system.
## Keybindings:

Ctrl+E Save as  
Ctrl+W Save  
Ctrl+O Open file  
Ctrl+X Exit  
Ctrl+H Show help menu (Ctrl+Z for windows)  
Ctrl+T Toggle time format (Ctrl+Q for windows)  
Ctrl+G Set word goal  
Ctrl+N Mark line as chapter title  
Ctrl+L Open chapter outline menu (Ctrl+R for windows)  
Ctrl+I Open import/export menu  
Ctrl+K Jump to line (Ctrl+U for windows)  

## Install and Launch Bramble
To start off, download the [latest release](https://github.com/cwolfe1080/bramble/releases/latest), tar.gz or zip, whichever works best for you.  
Once you have the file downloaded, navigate your downloads folder and unzip/unpack the files.  
Find the ```bramble.py``` file and move it to whichever folder your heart desires (or don't move it at all).  
When you're ready to launch Bramble, navigate to the folder that the ```bramble.py``` file is stored in, and run ```python bramble.py``` (some systems may require you to run ```python3 bramble.py``` instead).  

## Filesaving features and behavior
### Filetype
When you save or open a file on Bramble, Bramble automatically adds the '.txt' to the end of what you entered. For example, if you're trying to open a file named ```story.txt```, click ctrl+o and then enter 'story'. Bramble will automatically add the '.txt' onto the end. This same principle applies with saving, importing, and exporting files, and opening them from the command line as well.  
### Importing and Exporting vs Opening and Saving
To save information about your document, Bramble includes this information at the top of any file that you save. When trying to use this same file for another program, things can get messy. This is why Bramble has import and export options. Simply, importing is for opening plaintext files that you haven't opened with Bramble before. Once you save this file that you've imported, it will have extra document information stored at the top of the file. Exporting is when you don't want this extra information at the top of your file. This might be useful if you want to continue writing what you've already written, but in a different program or software. Exporting removes the extra information from the top of the file. When you export, you will get a new file named ```(filename)_clean.txt```.   So, how's this different from saving and opening? Well, opening a file is for when you want to open a file that you've saved using Bramble before. When you open a file, Bramble reads the important extra information that it saves at the top of your file. Unlike exporting, saving on the other hand does not get rid of the extra information at the top of your file. It saves it so that Bramble knows information about the document, like the chapters and your word goal.  
## Features explained
### Word Goal
To set a word goal, press ctrl+g. This will prompt you to enter a value. Choose between 1 and 10000000 (technically it can go bigger than that). Leaving the prompt blank will cancel making a word goal, and you'll return to writing. If you've made a word goal, it will be displayed on the status bar, showing ```(words typed) / (word goal)```. Note that when you save a document, word goals are stored in the metadata, meaning that when you open up the document again, your word goal will still be there.
### Save as
To Save as, click ctrl+e. This will prompt you to name the file. Type in a name for your file, and the current buffer will be saved, as well as the metadata. When you save a file as, the filename is also set to the name you enter. Leaving the prompt blank will stop the file opening process and return you to writing. Please note that when you open a file, Bramble automatically attaches ```.txt``` to the end of it. For example, if you're trying to open a file named ```story.txt```, click ctrl+o, then enter story. Bramble will automatically add ```.txt``` onto the end and the file ```story.txt``` will be loaded into the buffer. Also note that if you're editing a new document, to use Save (ctrl+w) you must first Save as.
### Save
To save the current buffer, press ctrl+w. This will save the current buffer to the current filename. If the file has been successfully saved, a popup message will appear telling that the file has been saved. Note that if you are editing a new file, before you can save, you must first Save As (ctrl+e).
### Open File
To open a file, press ctrl+o. This will prompt you to enter the name of the file that you wish to open and load into the buffer. Leaving this blank will cancel the file opening process. If the file that you entered does not exist, no file will open and the buffer will not be modified. If the file successfully opens, it will load into the buffer and the filename will be changed to the name of the file that you just opened. Note that Bramble automatically adds ```.txt``` to the end of what you type. For example, if you're trying to open a file named ```story.txt```, click ctrl+o, then type ```story```. Once you click enter, Bramble will automatically add ```.txt``` to the end, and the file named ```story.txt``` will be loaded into the buffer. Upon opening a file, the metadata will also be loaded in.
### Exit
To exit Bramble, click ctrl+x. If you've made changes to your current buffer since your last save (or you haven't saved at all), a popup will show telling you that you have unsaved changes, and asking you if you'd like to discard then. To discard you changes, click 'y'. To return to editing, click 'n'. If you haven't made any changes to your buffer since your last save (or you haven't made any changes at all), Bramble will stop running and you will be returned to your terminal interface.
### Help menu
If at any time, you need help while using Bramble, you can click ctrl+h. This will open a menu showing the keybindings and their corresponding actions. This will also give you a link to the Bramble GitHub page. To exit out of the help menu, press any key on your keyboard.
### Time format
In the status bar at the bottom of your screen, the local time is displayed. To cycle between a 24-hour time format and a 12-hour time format, click ctrl+t. Please note that the time format is saved in the files metadata, meaning that when you load in a file that you've saved, the local time display on the status bar will automatically change to the time format that you had been using on that file.
### Mark Chapter
To mark a line as a chapter title, click ctrl+n. If the line is already a chapter title, it will unmark the line. Chapter titles are useful when you want to easily break up your story into parts, and they're perfect for chapters in novels. All lines that are marked chapters will show up in the chapter outline menu. In the outline menu, you can easily jump between your chapters. So when exactly should you use a chapter marker? If you're writing a novel, mark lines that say or are similar to 'Chapter 1', 'Chapter 1 - The Beginning', or just 'The Beginning'. Then, you can use the chapter outline menu to easily navigate between your chapters. Note that chapter markers are stored in the metadata, so once you save a buffer with chapter markers, you will be able to open up the file later and the chapter markers will still be in their same positions.
### Chapter outline menu
To easily jump between your chapter markers, or just to view the chapters themselves, click ctrl+l. To jump to a chapter marker, click the number that corresponds with the chapter that you'd like to move your cursor to. Pressing any other key will close the menu, and your cursor will return to its last position. If you haven't made any chapter markers, you will simply get a pop-up message saying that you haven't marked any chapters.
### Import/Export Menu
Clicking Ctrl+I will open the import/export menu. To Import a file, click ctrl+i and then 2. You will be prompted to type in the name of the file you'd like to import. To export a file, click ctrl+i and then press 1. The current buffer will then be exported.
### Jump to line
To jump to a line, press ctrl+k. This will open prompt asking which line you'd like to jump to. Enter a number and your cursor will move to the beginning of that line. If the number that you enter is 0 or smaller, the cursor will move to line 1. If the number you enter is larger than the number of lines in the buffer, the cursor will move as far down as it can go. If you leave the prompt blank, your cursor will return to its original position and you can continue writing where you left off.
### Open file from terminal
When starting Bramble, you can open a file straight from the terminal. To do so, run ```python bramble.py documentname```*. Be sure that you don't put ```.txt``` on the end, since Bramble will automatically do this step for you.

*You may need to run command using ```python3``` instead of ```python```. For example, ```python3 bramble.py documentname```.

## Metadata Format
Bramble uses metadata to save where your chapter markers are, what your word goal is, and which time format you were using.
### Chapter markers
Chapter markers are shown in the metadata next to a c. For example, if you have a marker at line 23, in the metadata there will be a ```c:23```. If you have multiple chapter markers, they will all be shown. For example, if you have a marker at line 23 and one at line 72:  
```
c: 23  
c: 72
```
Please note that manipulating these chapter markers using other text editing tools may cause problems next time you load the document into Bramble.
### Word goal
Your word goal is saved through metadata next to a g. For example, if you have a word goal of 2000, in the metadata there will be a ```g: 2000```. If there is no word goal set, the value will be 0.
### Time format
Your time format is saved through metadata next to a t. If you are using the 24-hour time format, ```t: True``` will be in the metadata. If you are using the 12-hour time format, ```t: False``` will be in the metadata.