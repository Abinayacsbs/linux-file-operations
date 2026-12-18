# Linux File Operations - Task 01

## Objective
Practice Linux file creation, appending, renaming, and modification-time sorting.

## Tasks Completed

1. Created two text files, file1.txt and file2.txt, with distinct content.
2. Appended file2.txt to file1.txt using:
   cat file2.txt >> file1.txt
3. Created 20 numbered text files (01.txt to 20.txt) in a separate lab directory.
4. Renamed 01.txt to 05.txt with the .yml extension using the mv command.
5. Listed the five most recently modified files using:
   ls -lt --time-style=long-iso | head -n 6

## Verification

- Displayed the combined content using cat file1.txt.
- Verified 5 .yml files.
- Verified 15 .txt files.
- Confirmed a total of 20 files in the lab directory.
- Checked the five most recently modified files.

## Linux Commands Practiced

mkdir, cd, echo, cat, mv, ls, find, wc, and for loops.

## Conclusion

Successfully completed and verified the Linux file operations task.
