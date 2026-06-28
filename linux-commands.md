## Structure of Linux Command
- A linux command has the following structure:
Command name + options + args 

Ex:   
In a directory, there is `abc.txt` file.
```
cat -n abc.txt

cat --number abc.txt

```
- cat is command name
- `abc.txt` is arg
- -n is option
- Option always have single or  double command.

# ls Command
- The `ls` command lists files and directories.   
 ### Example:  
## Options
- `-l` → show detailed list (permissions, size, date)  
- `-a` → show all files (including hidden files)  
- `-h` → show sizes in human readable format (KB, MB)  
- `-t` → sort by time (newest first)  
- `-r` → reverse order  
- `-R` → list subdirectories recursively  
- `-S` → sort by file size (largest first)  
Combined Options:
- `ls -alh` → all files + detailed list + readable sizes  
- `ls -lt` → detailed list sorted by latest files  
- `ls -alht` → all files + details + sizes + sorted by time  
- `ls -lhS` → detailed list sorted by file size  
- `ls -lc` → show detailed list sorted by change time  
- `ls -lu` → show detailed list sorted by access time  

# ncal command
- ncal command always shows  calendar  
### Example:   
- -w → display week numbers  
- -m → show calendar for a specific month


# man Command
- The `man` command shows the manual (help) of a command.  
### Example:  
man ls

# cd Command
- The `cd` command is used to change directory (go to a folder).  
### Example:  
cd .  
cd ..  
cd /  
cd ~  
cd /home  
cd -  
cd Documents  
### Options   
- `cd .` → stay in the current directory  
- `cd ..` → go to the parent directory  
- `cd /` → go to the root directory  
- `cd ~` → go to current user's home directory  
- `cd /home` → go to home directory folder  
- `cd -` → go to previous directory  
- `cd folder_name` → go to a specific folder  

# pwd Command
- The `pwd` command shows the current directory.  
### Example:  
pwd  
pwd -L  
pwd -P  
### Options: 
- `-L` → show logical path (default)  
- `-P` → show physical path (real path, without symlinks)  

# cat command
### Definition:  
- The cat command is used to display the contents of a file in the terminal.  
### Explanation:  
- It reads a file and shows its text output on the screen.  
### Command:  
cat filename  
### Example:  
cat home.html  
### Common cat Command Options    
1. -n  
Shows line numbers.  
Example:
cat -n file.txt
2. -b  
Shows line numbers only for non-empty lines.  
Example:  
cat -b file.txt  
3. -s  
Removes repeated empty lines.  
Example:  
cat -s file.txt  
4. -E  
Shows $ at the end of each line.  
Example:  
cat -E file.txt

# nano Command
### Definition:
- The nano command is a simple text editor used in Linux to create and edit files.  
### Explanation:  
- It allows users to write, edit, and save text files directly from the terminal.  
### Command:  
nano filename  
### Example:  
nano notes.txt  
### Common nano Shortcuts  
1. Ctrl + O
Save file
2. Ctrl + X
Exit nano
3. Ctrl + K
Cut/Delete line
4. Ctrl + U
Paste line
5. Ctrl + W
Search text
6. Ctrl + C
Show cursor position

# mkdir Command 
### Definition:
- The mkdir command is used to create a new directory (folder) in Linux.  
### Explanation:  
- It allows users to create one or more folders from the terminal.  
### Command:
mkdir foldername
### Example:
mkdir project  
### Common mkdir Options
1. -p
Creates parent directories if they do not exist.
Example:
mkdir -p project/html
2. -v
Shows a message for each created directory.
Example:
mkdir -v test
3. -m
Sets permissions while creating the directory.
Example:
mkdir -m 755 myfolder

# touch Command
### Definition:
- The touch command is used to create a new empty file in Linux.
### Explanation:
- If the file does not exist, touch creates it.
- If the file already exists, it updates the file timestamp.
### Command:
touch filename
### Example:
touch home.html
### Common touch Options
1. -a  
Updates only access time.  
Example:  
touch -a file.txt
2. -m  
Updates only modification time.  
Example:  
touch -m file.txt
3. -c  
Does not create file if it does not exist.  
Example:  
touch -c test.txt

# cp Command
### Definition:
- The cp command is used to copy files and folders in Linux.
### Explanation:
- It creates a duplicate copy of a file or directory.
### Command:
cp source destination
### Example:
cp file.txt backup.txt
### Common cp Options
1. -r  
Copies directories recursively.  
Example:  
cp -r project backup
2. -v  
Shows detailed copy process.  
Example:  
cp -v file.txt backup.txt
3. -i  
Asks before overwriting files.  
Example:  
cp -i file.txt backup.txt

# mv Command
### Definition:
- The mv command is used to move or rename files and folders in Linux.
### Explanation:
- It can move files from one location to another or change their names.
### command:
mv source destination
### Example:
mv file.txt documents/
### Rename Example:
mv oldname.txt newname.txt
### Common mv Options
1. -i  
Asks before overwriting files.  
Example:  
mv -i file.txt backup/
2. -v  
Shows detailed moving process.  
Example:  
mv -v file.txt docs/
3. -n  
Prevents overwriting existing files.  
Example:  
mv -n file.txt docs/

# rm Command
### Definition:
- The rm command is used to remove/delete files and directories in Linux.
### Explanation:
- It permanently deletes files or folders from the system.
### Command:
rm filename
### Example:
rm file.txt
### Common rm Options
1. -r  
Removes directories and their contents recursively.  
Example:  
rm -r project
2. -f  
Force delete without confirmation.  
Example:  
rm -f file.txt
3. -i  
Asks before deleting files.  
Example:  
rm -i notes.txt

# rmdir Command
### Definition:
- The rmdir command is used to remove/delete empty directories in Linux.
### Explanation:
- It deletes only empty folders. If the directory contains files or folders, rmdir will not work.
### Command:
rmdir foldername
### Example:
rmdir project
### Common rmdir Options
1. -v  
Shows a message for each removed directory.  
Example:  
rmdir -v test
2. -p  
Removes parent directories if they become empty.  
Example:  
rmdir -p project/html

# echo Command
### Definition:
- The echo command is used to display text or variables in the terminal.
### Explanation:
- It prints text output on the screen.
### Command:
echo text
### Example:
echo Hello Linux
### Common echo Options
1. -n  
Does not print a new line.  
Example:  
echo -n Hello
2. -e  
Enables escape characters.  
Example:  
echo -e "Hello\nLinux"

# Head Command
### Definition:
- The head command is used to display the beginning lines of a file.
### Explanation:
- By default, it shows the first 10 lines of a file.
### Command:
head filename
### Example:
head notes.txt
### Common head Options
1. -n  
Shows specific number of lines.  
Example:  
head -n 5 notes.txt

# Tail Command
### Definition:
- The tail command is used to display the ending lines of a file.
### Explanation:
- By default, it shows the last 10 lines of a file.
### Command:
tail filename
### Example:
tail notes.txt
### Common tail Options
1. -n  
Shows specific number of lines.  
Example:  
tail -n 5 notes.txt
2. -f  
Displays live updates of a file.  
Example:  
tail -f log.txt

# Standard Output 
- When a program or command is executed in the terminal, it generates output that can be displayed directly in the terminal window. This output is known as the standard output.
>   = Redirect output (overwrite file)
>>  = Redirect output (append/add text)
 
# less Command
### Definition:
- The less command is used to view file contents one page at a time.
### Explanation:
- It allows scrolling up and down through large files in the terminal.
### Command:
less filename

# sort Command
### Definition:
- The sort command is used to arrange lines of text in alphabetical or numerical order.
### Command:
sort filename
### Example:
sort names.txt
### Options:
-r  → reverse sorting  
-n  → numeric sorting  
-u  → remove duplicate lines  
-k  → sort by specific column  
-o  → save output to a file

## Pipe Operator ( | )
### Definition:
- The pipe operator is used to send the output of one command as input to another command.
### Explanation:
- It connects two commands together.
### Syntax:
command1 | command2
### Example:
cat names.txt | sort
### Explanation:
cat names.txt   → reads file  
|                → sends output  
sort             → sorts the datals  
### More Examples:
ls | less  
cat file.txt | grep hello  
history | sort
