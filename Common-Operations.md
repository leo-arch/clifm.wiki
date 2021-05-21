# Common Operations

## Navigation
| Action | Command | Keybinding
|---|---|---|
| Change directory to DIR | DIR | |
| Change to HOME | cd | Alt-e / Home |
| Change to / | / | Alt-r |
| Go back | b | Shift-Left / Alt-j |
| Go forward | f | Shift-Right / Alt-k | 
| Switch workspaces | ws[1-8] | Alt-[1-4] |
| Reprint files in current directory | rf | Ctrl-r |
| Go to parent directory | .. | Shift-up / Alt-u |
| Jump to /some/deep/directory* | j so dir |
| Go up 2 directories** | ... | |
| Bookmarks*** | bm | Alt-b |
| Change to pinned directory**** | , | |
| Change to mountpoint | mp | Alt-m |
| Change to last visited directory | | Ctrl-Alt-j |
| Change to first visited directory | | Ctrl-Alt-k |
| Print directory history | bh, fh | Alt-h |

**NOTES**

\* Only provided /some/deep/directory has been already visited and is in the jump database. See the jump section for more information.

\** Fastback function: Each dot (.) after the first two dots means one more directory to go up. Thus, to go up four directories at once enter 5 dots: .....

\*** Once in the bookmark screen, just enter the ELN corresponding to the desired file/directory or its shortcut. See the bookmarks section.

\**** A directory should be pinned. See the pin a directory section.

## File Operations

| Operation | Command | Keybinding
| --- | --- | --- |
| Copy FILE1 to FILE2 | c FILE1 FILE2 | |
| Move FILE2 to FILE2 | m FILE1 FILE2 | |
| Delete FILE | r FILE | |
| Rename FILE1 into FILE2 | m FILE1 FILE2 | |
| Trash FILE(s) | t FILE(s) | |
| List trashed files | t | |
| Restore (undelete) trashed files | u |  Ctrl-Alt-u |
| Empty the trash can | t clear | |
| Remove FILE from trash | t del | |
| Archive/compress FILE(s) | ac FILE(s) | |
| Dearchive/decompress FILE | ad FILE | |
| Bulk rename FILE(s) | br FILE(s) | |
| Toggle executable bit from FILE(s) | te FILE(s) | |
| Export FILE(s) | exp FILE(s) | |
| Select FILE(s) | s FILE(s) | |
| Select all files in the current directory | s * .* | Alt-a |
| Deselect all selected files | ds * | Alt-d |
| Copy selected files into current directory | c sel | |
| Copy selected files into DIR | c sel DIR | Ctrl-Atl-v | 
| Move selected files into current directory | m sel | Ctrl-Alt-n |
| Move selected files into DIR | m sel DIR | |
| Remove selected files | r sel | Ctrl-Alt-d |
| Trash selected files | t sel | Ctrl-Alt-t | 
| Bulk rename selected files | br sel | Ctrl-Alt-r |
| Export selected files | exp sel | Ctrl-Alt-e |
| Archive selected files | ac sel | Ctrl-Alt-a |
| Open/change to last selected file | | Ctrl-Alt-g | |
| Bookmark last selected file | | Ctrl-Alt-b |
