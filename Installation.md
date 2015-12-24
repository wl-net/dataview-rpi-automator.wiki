# Overview

This install guide assumes you are using the latest version of raspbian. On a Raspberry PI 2 this should take  under 30 minutes.

# Installing Python 3.4

First install python3-pip (you will need this later):
<pre>
sudo apt-get install python3-pip
</pre>

<pre>
$ wget https://www.python.org/ftp/python/3.4.1/Python-3.4.1.tgz
$ tar xvf Python-3.4.1.tgz
$ cd Python-3.4.1
$ ./configure --prefix=/opt/python3.4 
$ make
$ sudo make install
$ cd ..
$ wget https://pypi.python.org/packages/source/p/pip/pip-6.0.8.tar.gz#md5=2332e6f97e75ded3bddde0ced01dbda3
$ tar xvf pip-6.0.8.tar.gz
$ cd pip-6.0.8
$ PYTHONPATH=/usr/lib/python3/dist-packages /opt/python3.4/bin/python3 setup.py build
$ sudo  /opt/python3.4/bin/python3 setup.py install --prefix /opt/python3.4/
$ /opt/python3.4/bin/pip3.4 install aiohttp
</pre>

# Setting up Automator

<pre>
$ git clone https://github.com/wl-net/dataview-rpi-automator.git
</pre>