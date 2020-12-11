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
1.b Update your aliases so that python3 will refer to python3.8
```bash
sudo update-alternatives --install /usr/bin/python3 python /usr/local/bin/python3.8 1
```

2. Install pipenv and tox globally using pip3 (use `sudo` to install them globally)
```bash
sudo pip3 install pipenv tox
```

3. As python-opencv fails to install on raspberries when using pip and python 3.7+ this dependency needs to be installed manually with
```bash
sudo apt install python3-opencv
```
3.b As we could not use pip to install openCV we need to install some additional dependencies globally as
```bash
sudo apt-get install libcblas-dev
sudo apt-get install libhdf5-dev
sudo apt-get install libhdf5-serial-dev
sudo apt-get install libatlas-base-dev
sudo apt-get install libjasper-dev 
sudo apt-get install libqtgui4 
sudo apt-get install libqt4-test
```

4. Clone this repository on the Pi 
```bash
 git clone <repo https/ssh>
```

5. Cd in the clone and create an empty virtual environment and ooen the virtualenv
```bash
pipenv --python 3.8
pipenv shell
```
6. Install dependencies in the virtualenv after inside and in the same folder as setup.py. This step should be always repeated when the dependencies change during the development.
```bash
pip install .
```
