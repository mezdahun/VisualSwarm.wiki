A few initializations should be made on the Pies before the software can be deployed on them.

1. Makes ure you have python3.8 or higher. If you have lower python versions please install python 3.8 by running this in your terminal:
```bash
sudo apt-get install -y build-essential tk-dev libncurses5-dev \
libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev \
libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev

version=3.8.5

wget https://www.python.org/ftp/python/$version/Python-$version.tgz

tar zxf Python-$version.tgz
cd Python-$version
./configure --enable-optimizations
make -j4
sudo make altinstall
```
2. Install pipenv and tox globally using pip3(or pip if you don't have 2.xx python and pip versions) (use sudo to install them globally)