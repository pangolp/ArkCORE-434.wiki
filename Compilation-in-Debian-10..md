### 1. Installation of dependencies.
`sudo apt-get update && sudo apt-get install git cmake make gcc g++ clang default-libmysqlclient-dev libssl-dev libbz2-dev libreadline-dev libncurses-dev mariadb-server libace-6.* libace-dev -y`

(With the **-y** we avoid that it asks us if we are sure and proceeds to install it these dependencies.)

### 2. Clone the repository
`git clone https://github.com/gpn39f/ArkCORE-434.git --branch master --single-branch ArkCORE`

### We create the solution with cmake
`cd ArkCORE && mkdir build && cd build`

`cmake ../ -DCMAKE_INSTALL_PREFIX=$HOME/ArkCORE-server/ -DTOOLS=0 -DSCRIPTS=1`

`make -j 4`

`make install`

(Then, replacing **4** with the number of threads that you want to execute)