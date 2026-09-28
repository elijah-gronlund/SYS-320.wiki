### Introduction to Scripting 
---
```
<shebang>
<commands>
<comments>

#!/bin/bash
# commented out line
echo "My first bash script!"
```

## Functions 
---
Syntax 
```
function_name() {
commands
}
```

Function with variable:
```
greet(){
echo "Hello, $1"
}
```
To call this function `greet name`

### Math Function
---
To call a math function you must use double parentheses
```
echo $(($1+$2))
``` 
This can also be used in a line of text: 
```
echo "The sun of $1 and $2 is (($1+$2))
```
This can also be used in a line of text 
```
echo "The sum of $1 and $2 is (($1+$2))"
```