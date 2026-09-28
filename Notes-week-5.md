### Notes for class 
---
### Read command 
Allows us to capture keyboard input and store it in a variable
```
read [options] [variable to read]

read -p "Enter the path for the script" script_path
echo "You entered $script_path"
```
Multiple Values from Keyboard 
```
read -p "Enter the directory and file" dir f
[keyboard entry]
echo "$dir $f"
```
---
### Exit status 
---
- When we run commands, they send their exit status to the system 
- exit status is from 0-255 indicating success or failure 
- 0 = Successful 

### Boolean Ture/False 
- True built in value is 0
- False built in value is 1 
- if you echo the status of true/false it will echo the associated value (0 or 1)

---
### Test Commands 
- Is Equivalent to `[]`
- Command to display command status 
- Returns exit status 0 when expression is true 
- Returns exit status 1 when expression is false 
---
### Integer Expression
Syntax 
```
[[ integer2 [test] integer2 ]]
```
|Test|Function|
|--|--|
|-lt|Less than|
|-gt|Greater Than|
|-eq|Equal to|
|-ne|Not Equal to|
|-ge|Greater than or equal to|
|-le|Less than or equal to|

### File Expression 
Syntax
```
[[ [test] file ]]
```
|Test|Function|
|--|--|
|-d|File Exists and is in directory|
|-e|File Exists|
|-f|File exists and is regular|
|-G|File Exists and is owned by effective group|
|-L|File is a symbolic link|
|-r|File exists and is writable|
|-w||
|||
### Working with variables and expressions work 
---
Having the user enter two numbers and then comparing them 
<img width="646" height="403" alt="image" src="https://github.com/user-attachments/assets/9a5e7926-1ada-4f38-ade8-4ed38069a2c2" />

### Value $REPLY 
Working with the built in $REPLY variable that the system has 
<img width="556" height="160" alt="image" src="https://github.com/user-attachments/assets/fde28649-c26e-43ea-ab70-5f18a7c7313e" />

---
Comparing two strings together and seeing which is greater 
<img width="566" height="190" alt="image" src="https://github.com/user-attachments/assets/458d04f6-2f44-42f0-8894-d541b55f5910" />
