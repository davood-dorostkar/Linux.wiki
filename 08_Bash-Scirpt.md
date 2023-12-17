# Functions
## Definition
use either one:
```
function_name () {
  commands
}
```
```
function_name () { commands; }
```
```
function function_name {
  commands
}
```
```
function function_name { commands; }
```
## Variable Scopes
```
var1='A'
var2='B'

my_function () {
  local var1='C'
  var2='D'
  echo "Inside function: var1: $var1, var2: $var2"
}
```
## Return Values
first option:
```
my_function () {
  func_result="some result"
}
```
second option:
```
my_function () {
  local func_result="some result"
  echo "$func_result"
}
```
return error code:
```
my_function () {
  echo "some result"
  return 55
}
```
## Pass Arguments
```
greeting () {
  echo "Hello $1"
}

greeting "Joe"
```
### Check if file/directory exists:
[link](https://linuxize.com/post/bash-check-if-file-exists/)
```
test -f /etc/resolv.conf && echo "$FILE exists."
```
```
[ -f /etc/resolv.conf ] && echo "$FILE exists."
```
```
[[ -f /etc/resolv.conf ]] && echo "$FILE exists."
```

### Comparisons
[link](https://tldp.org/LDP/abs/html/comparison-ops.html)
```
if [ "$a" -gt "$b" ]
```
```
(("$a" <= "$b"))
```
### Exit loops
[link](https://phoenixnap.com/kb/bash-break#:~:text=In%20Bash%20scripting%2C%20a%20break,before%20the%20end%20condition%20happens.)
```
#!/bin/bash

i=0

while [[ $i -lt 11 ]] 
do
        if [[ "$i" == '2' ]]
        then
                break
        fi
        ((i++))
done

echo "Done!"
```