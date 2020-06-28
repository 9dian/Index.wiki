# Debug
## With bash 4.1 or later:
<pre>
#!/bin/bash

exec 5> command.txt
BASH_XTRACEFD="5"

echo -n "hello "

set -x
echo -n world
set +x

echo "!"
</pre>

## Output to stdout (FD 1):
<pre>
hello world!
</pre>
## Output to command.txt (FD 5):
<pre>
+ echo -n world
+ set +x
</pre>

## GPU/CPU/TPU
<pre>
 lshw -C display
 lshw -numeric -C display
</pre>

# VIM
### Java变量名 to SQL字段名

`:%s/\<\u\|\l\u/\= join(split(tolower(submatch(0)), '\zs'), '_')/gc`

or 不是以大写字母开头

`:%s/\l\u/\= join(split(tolower(submatch(0)), '\zs'), '_')/gc` 

### SQL/json字段名 to Java变量名
%s#_\l#\= toupper(split(submatch(0), '_')[0])#g

### reverse the order of lines in a file
:g/^/m0
