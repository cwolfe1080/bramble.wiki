# Welcome to the bramble wiki!

Bramble is a simple, lightweight word processor for writerdecks that is written in python.


## Newest Update:
 - Jump to line function
## Keybindings:

Ctrl+E Save as  
Ctrl+W Save  
Ctrl+O Open file  
Ctrl+X Exit  
Ctrl+H Show help menu  
Ctrl+T Toggle time format  
Ctrl+G Set word goal  
Ctrl+N Mark line as chapter title  
Ctrl+I Open import/export menu  
Ctrl+K Jump to line  

## Install and Launch Bramble
To start off, download the [latest release](https://github.com/cwolfe1080/bramble/releases/latest), tar.gz or zip, whichever works best for you.  
Once you have the file downloaded, navigate your downloads folder and unzip/unpack the files.  
Find the ```bramble.py``` file and move it to whichever folder your heart desires (or don't move it at all).  
When you're ready to launch Bramble, navigate to the folder that the ```bramble.py``` file is stored in, and run ```python bramble.py```.  

## Filesaving features and behavior
### Filetype
When you save or open a file on Bramble, Bramble automatically adds the '.txt' to the end of what you entered. For example, if you're trying to open a file named ```story.txt```, click ctrl+o and then enter 'story'. Bramble will automatically add the '.txt' onto the end. This same principle applies with saving, importing, and exporting files as well.  
### Importing and Exporting vs Opening and Saving
To save information about your document, Bramble includes this information at the top of any file that you save. When trying to use this same file for another program, things can get messy. This is why Bramble has import and export options. Simply, importing is for opening plaintext files that you haven't opened with Bramble before. Once you save this file that you've imported, it will have extra document information stored at the top of the file. Exporting is when you don't want this extra information at the top of your file. This might be useful if you want to continue writing what you've already written, but in a different program or software. Exporting removes the extra information from the top of the file. When you export, you will get a new file named ```(filename)_clean.txt```.   So, how's this different from saving and opening? Well, opening a file is for when you want to open a file that you've saved using Bramble before. When you open a file, Bramble reads the important extra information that it saves at the top of your file. Unlike exporting, saving on the other hand does not get rid of the extra information at the top of your file. It saves it so that Bramble knows information about the document, like the chapters and your word goal.  
## Features explained
### Word Goal
To set a word goal, press ctrl+g. This will prompt you to enter a value. Choose between 1 and 10000000 (technically it can go bigger than that). Leaving the prompt blank will cancel making a word goal, and you'll return to writing. If you've made a word goal, it will be displayed on the status bar, showing ```(words typed) / (word goal)```. Note that when you save a document, word goals are stored in the metadata, meaning that when you open up the document again, your word goal will still be there.
### Save as
To Save as, click ctrl+e. This will prompt you to name the file. Type in a name for your file, and the current buffer will be saved, as well as the metadata. When you save a file as, the filename is also set to the name you enter. Leaving the prompt blank will stop the file opening process and return you to writing. Please note that when you open a file, Bramble automatically attaches ```.txt``` to the end of it. For example, if you're trying to open a file named ```story.txt```, click ctrl+o, then enter story. Bramble will automatically add ```.txt``` onto the end and the file ```story.txt``` will be loaded into the buffer. Also note that do use Save (ctrl+w) you must first Save as.
### Save
To save the current buffer, press ctrl+w. This will save the current buffer to the current filename. If the file has been successfully saved, a popup message will appear telling that the file has been saved.