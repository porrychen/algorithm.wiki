Welcome to the algorithm wiki!

## Algorithm
go to [algorithm](https://github.com/porrychen/algorithm/wiki/Algorithm)

## Vim

### Show row number
>:set number

### Cut and paste:
* Position the cursor where you want to begin cutting.
* Press v to select characters (or uppercase V to select whole lines).
* Move the cursor to the end of what you want to cut.
* Press d to cut (or y to copy).
* Move to where you would like to paste.
* Press P to paste before the cursor, or p to paste after.

### comment
* First, go to the first line you want to comment, press **Ctrl + V**. This will put the editor in the VISUAL BLOCK mode.
* Then using the arrow key and select until the last line
* Now press **Shift + I**, which will put the editor in _INSERT_ mode and then press **#**. This will add a hash to the first line.
* Then press **Esc** (give it a second), and it will insert a # character on all other selected lines.

### uncomment
* First, go to the first line you want to comment, press **Ctrl + V**. This will put the editor in the VISUAL BLOCK mode.
* go down until the last commented line and press **x**, that will delete all the _#_ characters vertically.