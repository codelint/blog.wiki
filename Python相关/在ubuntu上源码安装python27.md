## 下载源码包

```bash
cd $SRC_DIR
wget https://www.python.org/ftp/python/2.7.18/Python-2.7.18.tgz
# 44.1.1 是最后一个版本支持2.7的版本
wget https://files.pythonhosted.org/packages/b2/40/4e00501c204b457f10fe410da0c97537214b2265247bc9a5bc6edd55b9e4/setuptools-44.1.1.zip
# 20.3.4 是最后一个支持2.7的版本
wget https://files.pythonhosted.org/packages/53/7f/55721ad0501a9076dbc354cc8c63ffc2d6f1ef360f49ad0fbcce19d68538/pip-20.3.4.tar.gz
```

## 安装依赖

```bash
sudo apt-get install build-essential checkinstall libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
```

## 编译安装

```bash
mkdir /opt/python
./configure --enable-optimizations --prefix=/opt/python
make
make install
```

## 测试

```bash
python -V
```

## PIP安装

```bash
export PYTHON_HOME=/opt/python
export PATH=$PYTHON_HOME/bin:$PATH
python -V
cd $SRC_DIR/setuptools-44.1.1
python ./setup.py install
cd $SRC_DIR/pip-20.3.4
python ./setup.py install
```



## 参考

* python2.7源码编译安装: https://blog.csdn.net/s_p_j/article/details/82392092 
* Ubuntu 20 编译安装 Python-2.7.18: https://blog.csdn.net/lsqtzj/article/details/114298091