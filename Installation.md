# Overview

This install guide assumes you are using the latest version of raspbian. On a Raspberry PI 2 this should take  under 30 minutes.

# Installing Python 3.5

First install python3-pip (you will need this later):
<pre>
sudo apt-get install python3-pip
</pre>

<pre>
$ wget https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tgz
$ tar xvf Python-3.5.1.tgz
$ cd Python-3.5.1
$ ./configure --prefix=/opt/python3.5
$ make
$ sudo make install
$ cd ..
$ /opt/python3.5/bin/python3 -m pip install aiohttp</pre>
</pre>
# Setting up Automator

<pre>
$ git clone https://github.com/wl-net/dataview-rpi-automator.git
</pre>