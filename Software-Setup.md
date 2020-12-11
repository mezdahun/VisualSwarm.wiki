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
2. Install pipenv and tox globally using pip3.8 (or pip3 if you don't have other 3.xx python and pip versions) (use `sudo` to install them globally)
```bash
sudo pip3.8 install pipenv tox
```

3. Clone this repository on the Pi 
```bash
 git clone <repo https/ssh>
```

4. Cd in the clone and create an empty virtual environment and ooen the virtualenv
```bash
pipenv --python 3.8
pipenv shell
```
5. Install dependencies in the virtualenv after inside and in the same folder as setup.py. This step should be always repeated when the dependencies change during the development.
```bash
pip install .
```
