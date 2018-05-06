# Knowledge base

## Requirements to run the daemon (zixxd) on Ubuntu 16.04 x64

After installing the OS, with super-user permissions, follow the steps below:

``apt update``

``apt install -y build-essential libzmq5 libboost-system1.58.0 libboost-filesystem1.58.0 libboost-program-options1.58.0 libboost_thread.so.1.58.0 libboost-chrono1.58.0 libminiupnpc10 libevent-pthreads-2.0-5 unzip ``

``wget http://download.oracle.com/berkeley-db/db-4.8.30.zip``

``unzip db-4.8.30.zip``

``cd db-4.8.30``

``cd build_unix/``

``../dist/configure --prefix=/usr/ --enable-cxx``

``make``

``make install``

