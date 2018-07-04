OS: Centos6.7
root

# 预置条件
## 安装python2.7.12
安装python2.7.12，但同时兼容yum使用python2.6.6

### 相关依赖包
    [root@dev /opt]$ yum groupinstall "Development Tools"
    [root@dev /opt]$ yum install zlib* openssl openssl-devel sqlite-devel -y

### Python2.7.2的安装源码包
    [root@dev /opt]$ wget http://www.python.org/ftp/python/2.7.12/Python-2.7.12.tar.xz
    [root@dev /opt]$ mv Python-2.7.12.tar.xz /usr/local
    [root@dev local]$ cd /usr/local
    [root@dev local]$ unxz Python-2.7.10.tar.xz
    [root@dev local]$ tar -vxf Python-2.7.10.tar

### 配置编译安装python2.7.12
    [root@dev /Python-2.7.12]$ ./configure --enable-shared --enable-loadable-sqlite-extensions --with-zlib
    #修改Setup.dist文件
    [root@dev /Python-2.7.12]$ vim ./Modules/Setup.dist
    #找到#zlib zlibmodule.c -I$(prefix)/include -L$(exec_prefix)/lib -lz去掉注释并保存`
    [root@dev /Python-2.7.12]$ make && make install

### 兼容python2.6.6的yum
    [root@dev ~]$ mv /usr/bin/python /usr/bin/python2.6.6
    [root@dev ~]$ ln -s /usr/local/bin/python2.7 /usr/bin/python
    #修改yum文件，将第一行的#!/usr/bin/python修改成  #!/usr/bin/python2.6.6
    [root@dev ~]$ vim /usr/bin/yum
    #查看python版本，已经更新为2.7.12
    [root@dev ~]$ python -V
    # 可选
    [root@dev ~]$ bash -s 'cat >> /etc/ld.so.conf << eof
    /usr/local/lib
    /usr/local/lib
    /usr/local/lib64
    eof'
    [root@dev ~]$ /sbin/ldconfig
    [root@dev ~]$ /sbin/ldconfig -v

### 安装pip
    [root@dev ~]$ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
    [root@dev ~]$ python get-pip.py
    [root@dev ~]$ pip -V

https://github.com/greenplum-db/gpdb/tree/5X_STABLE
### 安装依赖的python模块
    [root@dev ~]$ pip install psutil lockfile paramiko setuptools conan

### 安装cmake3
https://centos.pkgs.org/6/epel-x86_64/cmake3-3.6.1-3.el6.x86_64.rpm.html

    # Download the latest epel-release rpm from
    [root@dev ~]$ wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    #Install epel-release rpm:
    [root@dev ~]$ rpm -Uvh epel-release*rpm
    [root@dev ~]$ yum install cmake3
    [root@dev ~]$ ln -s /usr/bin/cmake3 /usr/bin/cmake
