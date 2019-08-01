# 在 Linux 上安装并运行 Jupyter
## 安装 Python 和 pip：
<pre>
sudo apt-get install python3-dev python3-pip 
sudo apt install python3-virtualenv
</pre>

## 在新目录中设置虚拟环境（这里我们称之为 mlcc-exercises）：
<pre>
mkdir mlcc-exercises
cd mlcc-exercises
virtualenv --no-site-package jupyter-env -p /usr/bin/python3
#  python3 -m virtualenv --no-site-package jupyter-env -p /usr/bin/python3
</pre>

## 设置并运行 Jupyter。

进入虚拟环境：
<pre>
source jupyter-env/bin/activate
</pre>
安装库：
<pre>
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple --ignore-installed --upgrade \
  tensorflow "matplotlib<3" pandas sklearn scipy seaborn ipython==5.7 notebook
</pre>

## 启动 Jupyter：
jupyter notebook
<pre>
ubuntu@dev01:/sandbox/mlcc-exercises_zh-CN$ jupyter notebook --ip=10.133.229.46 --notebook-dir=../mlcc-exercises_zh-CN
# jupyter notebook --ip=10.133.229.34 --notebook-dir=../mlcc_cn
</pre>