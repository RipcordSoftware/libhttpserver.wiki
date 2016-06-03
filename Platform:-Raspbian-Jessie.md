Raspbian comes with lots of nice development tools already installed. However we need a few extra bits:

```shell
apt-get install lcov

apt-get install libboost-thread-dev libboost-filesystem-dev libboost-date-time-dev \
    libboost-regex-dev libboost-system-dev
```

Clone the `libhttpserver` repository, change to the directory and type `make` to build the library.

To run the tests type `make test`.