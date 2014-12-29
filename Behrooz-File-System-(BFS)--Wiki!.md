Welcome to the BFS wiki!

 BFS is a distributed, scalable, replicated in-memory filesystem. BFS provides a posix compatible interface and can be mounted under any directory and be used same as a traditional filesystem such as Ext4 or NTFS. 


# Installation
BFS can be used in three different modes:
1. STANDALONE
  In this mode BFS is only an in-memory filesystem and data are not backed anywhere; therefore, data kept in BFS are not persistant and after unmount there is no trace of your data.
2. STANDALONE_SWIFT
  This mode is similar to STANDALONE mode; howerver, data are backed on a swift storage as well. In order to use this mode, it is necessary to provide a working configuration for Swift backend storage. 
3. DISTRIBUTED
  In this mode all the features of BFS are available. Different nodes in a cluster will have the same transparent access to the BFS. Data are distributed among nodes and are accessed through network. 

In order to compile BFS, you need to have the following dependencies in your system available:

 * GCC,G++ >= 4.9
 * POCO C++ libraries >= 1.6 
 * Swift_C++_SDK
 * FUSE >= 2.9.3
 * ZooKeeper >= 3.4.6 
 * PF_RING
 * ntp for clock synchronization

In the following, a brief explanation is provided for installing and configuring each of the required tools for BFS.

First you need to install common build tools which usually exist in every development machine. These packages can be installed using the following command in a debian based distribution:

     sudo aptitude install gcc-4.9 g++-4.9 make automake autoconf build-essential htop libcap2-bin

Note: it is necessary to have gcc and g++ >= 4.9 because BFS uses some features of C++ which are only include in g++ 4.9.

In order to patch fuse module, you will need kernel headers as well:

    sudo apt-get install linux-headers-$(uname -r)

POCO
 poco libraries can be downloaded and installed directly form POCO website:
   wget http://pocoproject.org/releases/poco-1.4.7/poco-1.4.7p1.tar.gz
   tar -xzvf poco*
   cd poco*
   ./configure --config=Linux --omit=Data/ODBC,Data/MySQL,Zip,NetSSL_OpenSSL,Crypto  --no-tests --no-samples --no-wstring
   make all -j 4
   sudo make install



