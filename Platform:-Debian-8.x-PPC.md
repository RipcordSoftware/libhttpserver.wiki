This guide is for Debian 8.x running on a PowerPC - most likely an Apple G4 or G5 based system.

As root install the following packages:

```shell
apt-get install gcc g++ make automake autoconf libtool
apt-get install git
apt-get install python-pip
apt-get install wget curl unzip
apt-get install libboost-all-dev
apt-get install zlib1g-dev
apt-get install pkg-config
apt-get install ruby lcov
```

Clone the `libhttpserver` repository, change to the directory and type `make` to build the library.

To run the tests type `make test`.