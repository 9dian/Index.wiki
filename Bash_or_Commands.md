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

