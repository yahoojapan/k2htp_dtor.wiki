# Building [![To Japanese](../wiki/images/en.png)](Build_jpn)
The build method for K2HTPDTOR and K2HTPDTORSVR is explained below.

1. Install prerequisites before compiling
 - Debian / Ubuntu
 ```
$ sudo aptitude update
$ sudo aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config libssl-dev libyaml-dev
 ```

 - Fedora / CentOS
 ```
$ sudo yum install git autoconf automake gcc libstdc++-devel gcc-c++ make libtool openssl-devel libyaml-devel
 ```

1. Clone source codes from Github
 ```
$ git clone git@github.com:yahoojapan/chmpx.gif
$ git submodule update --init --recursive
$ git clone --recursive git://github.com/yahoojapan/fullock
$ git clone --recursive git://github.com/yahoojapan/k2hash
$ git clone --recursive git://github.com/yahoojapan/chmpx
 ```

1. Building and installing FULLOCK
 ```
$ cd fullock
$ ./autoge,sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing K2HASH
 ```
$ cd k2hash
$ ./autoge,sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing CHMPX
 ```
$ cd chmpx
$ ./autoge,sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing K2HTPDTOR/K2HTPDTORSVR
 ```
$ ./autoge,sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```
