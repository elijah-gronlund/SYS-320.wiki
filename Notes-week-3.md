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







