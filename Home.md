## General Build
```bash
root@SenseHub:~/libzmq-4.2.4# ./autogen.sh
root@SenseHub:~/libzmq-4.2.4# ./configure --prefix=`pwd`/install
root@SenseHub:~/libzmq-4.2.4# make install
```

## Build with DRAFT
```bash
root@SenseHub:~/libzmq-4.2.4# ./autogen.sh
root@SenseHub:~/libzmq-4.2.4# ./configure --prefix=`pwd`/install --enable-drafts
root@SenseHub:~/libzmq-4.2.4# make install
```

## Build with PGM
```bash
root@SenseHub:~/libzmq-4.2.4# sudo apt-get install libpgm-dev
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  libpgm-5.2-0
The following NEW packages will be installed:
  libpgm-5.2-0 libpgm-dev
0 upgraded, 2 newly installed, 0 to remove and 154 not upgraded.
Need to get 321 kB of archives.
...

root@SenseHub:~/libzmq-4.2.4#  ./autogen.sh
root@SenseHub:~/libzmq-4.2.4#  ./configure --prefix=`pwd`/install --with-pgm
root@SenseHub:~/libzmq-4.2.4#  make install
```

