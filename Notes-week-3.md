## Linux Identity and Permissions  

---
### Ways to identify yourself 

- `id`  Tells you what groups you are apart  
- `whoami` Tells you what user you are currently logged in on as 
- `ls -l` Tells you all the files with the tag `rwx` 
  - `r` means read a file 
    - for directories traverse/access it 
  - `w` means to write to a file 
    - for directories you can Crease/delete/rename entries 
  - `x` means you can execute a file 
    - for directories you can list directory's contents 
- These are set in three bunches of `rwx` clusters the first is for the owner, the second is for the group, and the third is for any other. 
- For representing permission as numbers 
  - `r` = 4
  - `w` = 2 
  - `x` = 1 
- Permissions for a group and owner is expressed as the sum, so owner permissions rwx as a number would be 7 
---
### Changing permissions 

- `chmod` 
  - Command + New Permission + file / directory <br>
   `sudo chmod 754 thefile.txt`
- owner = `rwx`<br>
- group = `r-x`<br>
- other = `r--`<br>
---
### Data Streams Associated with a command 

- Standard input (stdin)
  - where command gets its input 
- standard output (stdout)
  - results from running a command 
- Standard error (stderr) 
  - Diagnostic messages <br>

The ls command accepts input from the keyboard (stdin), so it knows the redirection destination The output of ls, which normally goes to the terminal (stdout), is captured and sent instead of lsdata.txt

---

## Handling standard output 

- It can go to the terminal 
- We can send it to a file (redirection)
- we can use the output from one command as an input for another (piping)

---

## Redirecting data streams 

They all have there names but they also have numerical value representation 
- Stdin = 0 
- Stdout = 1
- stderr = 2



## Redirecting stderr and stdout to the same file 

` ls -l course/fall > fallcoruse.txt 2 > &1 `

- We cam suppress error and output messages by redirecting them to `/dev/null` this is known as the bit bucket 

---

## pipelines 

This allows you to take the output from one command and use that as the input of another command <br>
Syntax: Command1 | Command2 <br> <br>
`grep` 

This is a command that searches a file for a specific pattern or regular expression <br> 
Syntax: `Command, pattern, File` <br>
example: `grep "goober" examples.txt` <br><br>

`sort` 

This allows you to sort a file <br> <br>
`uniq` 

Searches sorted lines of text for lines matching a specified pattern or regular expression by default removing all duplicates (only looks and lines next to one another when looking for patterns only looks at adjacent for duplicates)<br>
Syntax: Command, pipe, uniq command <br>
Example: `sort inventory.txt | uniq` <br><br>
`wc` 

This counts lines words bytes or characters in files or input <br>
Syntax: wc filename <br><br>
`cut` 

This is a command for extracting specific parts of each line of data, consider data in a table format; cut keeps some columns and ignored others <br>
Syntax: Command + options(delimiters & type of cut) + file <br>
- default delimiter for this command is going to be TAB (a delimiter is a character or sequence of characters used to mark the boundary between separate pieces of data)



