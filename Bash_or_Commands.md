# 常用命令
##  命令获取外网IP 
If the Linux system is connected directly to the internet, the public and private IP addresses will be the same. However, in most cases they differ. Here is an example using the curl command.
```
$ curl ifconfig.me
216.239.32.10
$ curl icanhazip.com
216.239.32.10
$ curl ipecho.net/plain
216.239.32.10
$ curl ident.me
216.239.32.10
$ curl bot.whatismyipaddress.com
216.239.32.10
$ curl https://diagnostic.opendns.com/myip
216.239.32.10
$ curl http://checkip.amazonaws.com
216.239.32.10
$ curl http://whatismyip.akamai.com
216.239.32.10
```

## grep中特殊字符

## awk中特殊字符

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

# sed

## sed中特殊字符
https://unix.stackexchange.com/questions/32907/what-characters-do-i-need-to-escape-when-using-sed-in-a-sh-script

## 支持换号匹配
sed ':a;N;$!ba;s/\t#\n\tpap/NewString/g' file


## add BOM to csv file

### UTF-8

```

sed -i '1s/^\(\xef\xbb\xbf\)\?/\xef\xbb\xbf/' foo-*

sed -i '1s/^/\xef\xbb\xbf/' foo-*
```

### UTF-16
To add BOMs to the all the files that start with "foo-", you can use sed. sed has an option to make a backup.
```
sed -i '1s/^\(\xff\xfe\)\?/\xff\xfe/' foo-*
```
straceing this shows sed creates a temp file with a name starting with "sed". If you know for sure there is no BOM already, you can simplify the command:
```
sed -i '1s/^/\xff\xfe/' foo-*
```
Make sure you need to set UTF-16, because i.e. UTF-8 is different.

##  delete all blank lines.
```
sed '/./!d' intputfile
```
# VIM
### Java变量名 to SQL字段名

`:%s/\<\u\|\l\u/\= join(split(tolower(submatch(0)), '\zs'), '_')/gc`

or 不是以大写字母开头

`:%s/\l\u/\= join(split(tolower(submatch(0)), '\zs'), '_')/gc` 

### SQL/json字段名 to Java变量名
%s#_\l#\= toupper(split(submatch(0), '_')[0])#g

### reverse the order of lines in a file
:g/^/m0


### vim convert file format from dos to unix
If you do :e +ff=dos, you convert the file to DOS format; i.e. after writing, all line endings will be converted to CR-LF. You've mentioned that you cannot convert to the whole file to Unix format, but if converting to DOS is okay, then this is the solution.

For your function, you don't need to go through :normal, as the :e command is an Ex command, and those can be directly used in a function. You only need :normal for normal-mode commands like dd. Therefore, you can rewrite:

function! Fix_dos()
    " This would be the correct syntax, but no need for :normal:
    "execute "normal :e ++ff=dos\<cr>"
    " Also, no need for execute:
    "execute "e ++ff=dos"
    edit ++ff=dos
endfunction
In fact, I would define:

:command! FixDos edit ++ff=dos
If you cannot covert the entire file, you'll have to live with the ^M; best you can do is trying to hide them, as you've tried with concealing. This variant might catch more instances of ^M by also appying inside other syntax groups:

:syntax match Todo /\r/ conceal containedin=ALL

### 4.  
1,5s/\v(0\d)/\\=printf("%02d", substitute(submatch(0), '^0\+', '', 0)+1)/g
1,5s/\v(0\d)/\\=printf("%02d", substitute(submatch(0), '^0\+', '', '')+1)/g

### sql中日期自增
.s/\v(2020-?)([01]\d-?)([0-3]\d)/\\=printf("%s%s%02d", submatch(1), submatch(2), substitute(submatch(3), '^0\+', '', '')+1)/g
