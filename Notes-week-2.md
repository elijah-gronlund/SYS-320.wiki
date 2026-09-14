Different flags to use with ls

`ls -t` will order them by last modified by time
`ls - s` organized the files by size 

`cat` command displays the whole file 
`less` displays the file in the format of lines or pages 

What does `ls -l` display 

Type of entries 
- l link
- d directory 
- - regular file 
2 . access
- r read
- w write 
- x execute 
Then it shows 
- number of links 
- last modification time 
- size in bites
- name of entry 
---
The `file` command 

Returns the type of a file, returned from the examination of its content not by looking at the extension as windows does, command syntax. 
`command + option + argument`

The `type` command 

This command tells you what type of a command it is. or what it does on the system. It can tell you the command is built in it is added on it is a function etc. Tells us how the shell will interpret the command

The `which` command 

This command is used to locate the path of an executable. or show all paths of that executable. 

The `find` command 

command + starting point + search criteria & matching value/patterns  +  (optional) actions when found 

`*` is used as a wild card for example *.txt would look for any txt file. 

---

** Redirection 
This command `>` will create a file if it is not there. If it does exist then this will overwrite the file
This command will create a file if it is not there `>>` However if it is here then it will append the data to the file 


** Links
Links give us another way of referencing something 
this can be using a different name for the same file
Linux uses two different types of links
- Hard links 
- symbolic soft links 

Symbolic links is a filename that merely points to an existing path
so when the contents of that path are updated, the link gives access to the updated information
the link does not hold the contents of the file it just holds the path pointing to the content 

Creating a link 
general syntax
`ln -s <path><pointer to path>`
Inspecting link 
run ls after creating the link 