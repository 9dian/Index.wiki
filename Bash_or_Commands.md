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


## ubuntu 下载.deb包
```
apt-cache depends -i PACKAGE | awk '/Depends:/ {print $2}' | xargs  apt-get download && apt-get download PACKAGE
# Then you can install it in the directory you downloaded these as follows.
dpkg -i *.deb 
```

## ubuntu apt-offline
针对Debian-based分发版like Ubuntu, Linux Mint, or any other, 使用apt(APT package manager)安装.
```
$ sudo apt install apt-offline
```
如果使用的是Ubuntu 22.04 LTS (Jammy Jellyfish)或Ubuntu 20.04 LTS (Focal Fossa), 上述命令安装的是旧版的(1.8.4)Apt-Offline, which has Python-related deprecation issues.

To avoid this, consider downloading and installing version 1.8.5 from Ubuntu 23.04 (Lunar Lobster) from [pkgs.org](https://pkgs.org/download/apt-offline) and using the “sudo apt --fix-broken install” command if any broken package error occurs.

如果联网的只有windows机器, you can easily download the Python package for this tool from the [project release page] (https://github.com/rickysarraf/apt-offline/releases).


```
sudo apt-offline set --update --upgrade apt-offline.sig
sudo apt-offline set dstat.sig --install-packages dstat
sudo apt-offline set openssh.sig --install-packages openssh-server openssh-client

sudo apt-offline install dstat-bundle.zip

(test) fang@D30021064002:~/LocalPackage$ sudo apt-offline install dstat-bundle.zip

Proceeding with installation
dstat_0.7.4-6.1_all.deb file synced.

sudo apt install dstat
```

示例：
```
fang@D30021064002:~/LocalPackage$ sudo apt-offline set python3-.sig --install-packages python3-venv python3-xdg
Gathering installation details for package ['python3-venv', 'python3-xdg']
```

```
fang@D30016988002:~/LocalPackage$ scp fang@10.27.129.5:~/LocalPackage/python3-.sig .
python3-.sig 
fang@D30016988002:~/LocalPackage$ sudo apt-offline get python3-.sig -t 2 --bundle python3-.zip
[sudo] fang 的密码：

Fetching APT Data

Downloading python3-pip-whl - 1 MiB
Downloading python3-setuptools-whl - 769 KiB
python3-setuptools-whl done
Downloading python3.10-venv - 5 KiB
python3.10-venv done
Downloading python3-venv - 1 KiB
python3-pip-whl done
Downloading python3-xdg - 35 KiB
python3-xdg done
python3-venv done
  5 /   5 items: [##############################] 100.0% of 2 MiB
Downloaded data to /account/fang/LocalPackage/python3-.zip
```

```
fang@D30016988002:~/LocalPackage$ scp python3-.zip fang@10.27.129.5:~/LocalPackage/
python3-.zip 

fang@D30021064002:~/LocalPackage$ sudo apt-offline install python3-.zip
[sudo] password for fang:
Proceeding with installation
python3-setuptools-whl_59.6.0-1.2ubuntu0.22.04.1_all.deb file synced.
python3.10-venv_3.10.12-1~22.04.3_amd64.deb file synced.
python3-pip-whl_22.0.2+dfsg-1ubuntu0.4_all.deb file synced.
python3-xdg_0.27-2_all.deb file synced.
python3-venv_3.10.6-1~22.04_amd64.deb file synced.
```

前面install bundle只是synced， 最后还需执行apt install完成安装
```
fang@D30021064002:~/LocalPackage$ sudo apt install python3-venv python3-xdg
[sudo] password for fang:
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  python3-pip-whl python3-setuptools-whl python3.10-venv
The following NEW packages will be installed:
  python3-pip-whl python3-setuptools-whl python3-venv python3-xdg python3.10-venv
0 upgraded, 5 newly installed, 0 to remove and 126 not upgraded.
Need to get 0 B/2,511 kB of archives.
After this operation, 3,078 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Selecting previously unselected package python3-pip-whl.
(Reading database ... 78872 files and directories currently installed.)
Preparing to unpack .../python3-pip-whl_22.0.2+dfsg-1ubuntu0.4_all.deb ...
Unpacking python3-pip-whl (22.0.2+dfsg-1ubuntu0.4) ...
Selecting previously unselected package python3-setuptools-whl.
Preparing to unpack .../python3-setuptools-whl_59.6.0-1.2ubuntu0.22.04.1_all.deb ...
Unpacking python3-setuptools-whl (59.6.0-1.2ubuntu0.22.04.1) ...
Selecting previously unselected package python3.10-venv.
Preparing to unpack .../python3.10-venv_3.10.12-1~22.04.3_amd64.deb ...
Unpacking python3.10-venv (3.10.12-1~22.04.3) ...
Selecting previously unselected package python3-venv.
Preparing to unpack .../python3-venv_3.10.6-1~22.04_amd64.deb ...
Unpacking python3-venv (3.10.6-1~22.04) ...
Selecting previously unselected package python3-xdg.
Preparing to unpack .../python3-xdg_0.27-2_all.deb ...
Unpacking python3-xdg (0.27-2) ...
Setting up python3-setuptools-whl (59.6.0-1.2ubuntu0.22.04.1) ...
Setting up python3-pip-whl (22.0.2+dfsg-1ubuntu0.4) ...
Setting up python3-xdg (0.27-2) ...
Setting up python3.10-venv (3.10.12-1~22.04.3) ...
Setting up python3-venv (3.10.6-1~22.04) ...
Scanning processes...
Scanning processor microcode...
Scanning linux images...

Running kernel seems to be up-to-date.

The processor microcode seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
fang@D30021064002:~/LocalPackage$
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

# Bash test
### 文件/目录判断：
[ -a FILE ] 如果 FILE 存在则为真。

[ -b FILE ] 如果 FILE 存在且是一个块文件则返回为真。

[ -c FILE ] 如果 FILE 存在且是一个字符文件则返回为真。

[ -d FILE ] 如果 FILE 存在且是一个目录则返回为真。

[ -e FILE ] 如果 指定的文件或目录存在时返回为真。

[ -f FILE ] 如果 FILE 存在且是一个普通文件则返回为真。

[ -g FILE ] 如果 FILE 存在且设置了SGID则返回为真。

[ -h FILE ] 如果 FILE 存在且是一个符号符号链接文件则返回为真。（该选项在一些老系统上无效）

[ -k FILE ] 如果 FILE 存在且已经设置了冒险位则返回为真。

[ -p FILE ] 如果 FILE 存并且是命令管道时返回为真。

[ -r FILE ] 如果 FILE 存在且是可读的则返回为真。

[ -s FILE ] 如果 FILE 存在且大小非0时为真则返回为真。

[ -u FILE ] 如果 FILE 存在且设置了SUID位时返回为真。

[ -w FILE ] 如果 FILE 存在且是可写的则返回为真。（一个目录为了它的内容被访问必然是可执行的）

[ -x FILE ] 如果 FILE 存在且是可执行的则返回为真。

[ -O FILE ] 如果 FILE 存在且属有效用户ID则返回为真。

[ -G FILE ] 如果 FILE 存在且默认组为当前组则返回为真。（只检查系统默认组）

[ -L FILE ] 如果 FILE 存在且是一个符号连接则返回为真。

[ -N FILE ] 如果 FILE 存在 and has been mod如果ied since it was last read则返回为真。

[ -S FILE ] 如果 FILE 存在且是一个套接字则返回为真。

[ FILE1 -nt FILE2 ] 如果 FILE1 比 FILE2 新, 或者 FILE1 存在但是 FILE2 不存在则返回为真。

[ FILE1 -ot FILE2 ] 如果 FILE1 比 FILE2 老, 或者 FILE2 存在但是 FILE1 不存在则返回为真。

[ FILE1 -ef FILE2 ] 如果 FILE1 和 FILE2 指向相同的设备和节点号则返回为真。


### 字符串判断
[ -z STRING ] 如果STRING的长度为零则返回为真，即空是真

[ -n STRING ] 如果STRING的长度非零则返回为真，即非空是真

[ STRING1 ]　 如果字符串不为空则返回为真,与-n类似

[ STRING1 == STRING2 ] 如果两个字符串相同则返回为真

[ STRING1 != STRING2 ] 如果字符串不相同则返回为真

[ STRING1 < STRING2 ] 如果 “STRING1”字典排序在“STRING2”前面则返回为真。

[ STRING1 > STRING2 ] 如果 “STRING1”字典排序在“STRING2”后面则返回为真。


### 数值判断
[ INT1 -eq INT2 ] INT1和INT2两数相等返回为真 ,=

[ INT1 -ne INT2 ] INT1和INT2两数不等返回为真 ,<>

[ INT1 -gt INT2 ] INT1大于INT2返回为真 ,>

[ INT1 -ge INT2 ] INT1大于等于INT2返回为真,>=

[ INT1 -lt INT2 ] INT1小于INT2返回为真 ,<

[ INT1 -le INT2 ] INT1小于等于INT2返回为真,<=


### 逻辑判断
[ ! EXPR ] 逻辑非，如果 EXPR 是false则返回为真。
[ EXPR1 -a EXPR2 ] 逻辑与，如果 EXPR1 and EXPR2 全真则返回为真。
[ EXPR1 -o EXPR2 ] 逻辑或，如果 EXPR1 或者 EXPR2 为真则返回为真。
[ ] || [ ] 用OR来合并两个条件
[ ] && [ ] 用AND来合并两个条件


### 其他判断
[ -t FD ] 如果文件描述符 FD （默认值为1）打开且指向一个终端则返回为真

[ -o optionname ] 如果shell选项optionname开启则返回为真


## Cron Expression
ref: https://www.baeldung.com/cron-expressions 
Let's understand the cron expression.

It consists of five fields:

`<minute> <hour> <day-of-month> <month> <day-of-week> <command>`

## 3.1. Special Characters in Expression
* \*  (all) specifies that event should happen for every time unit. For example, “*” in the <minute> field means “for every minute.”
* ? (any) is utilized in the <day-of-month> and <day-of -week> fields to denote the arbitrary value and thus neglect the field value. For example, if we want to fire a script at “5th of every month” irrespective of what day of the week falls on that date, we specify a “?” in the <day-of-week> field.
* – (range) determines the value range. For example, “10-11” in the <hour> field means “10th and 11th hours.”
* , (values) specifies multiple values. For example, “MON, WED, FRI“ in <day-of-week> field means on the days “Monday, Wednesday and Friday.”
* / (increments) specifies the incremental values. For example, a “5/15” in the <minute> field means at “5, 20, 35 and 50 minutes of an hour.”
* L (last) has different meanings when used in various fields. For example, if it's applied in the <day-of-month> field, it means last day of the month, i.e. “31st of January” and so on as per the calendar month. It can be used with an offset value, like “L-3”, which denotes the “third to last day of the calendar month.” In <day-of-week>, it specifies the “last day of a week.” It can also be used with another value in <day-of-week>, like “6L”, which denotes the “last Friday.”
* W (weekday) determines the weekday (Monday to Friday) nearest to a given day of the month. For example, if we specify “10W” in the <day-of-month> field, it means the “weekday near to 10th of that month.” So if “10th” is a Saturday, the job will be triggered on “9th,” and if “10th” is a Sunday, it will trigger on “11th.” If we specify “1W” in <day-of-month> and if “1st” is Saturday, the job will be triggered on “3rd,” which is Monday, and it will not jump back to the previous month.
* \# specifies the “N-th” occurrence of a weekday of the month, for example, “third Friday of the month” can be indicated as “6#3”.


