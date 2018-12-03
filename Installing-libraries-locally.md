
## Prerequisites and post-installation actions

Before doing anything on EULER:

``` bash
module load new gcc/5.2.0 open_mpi/1.6.5
```

After any `~/.bashrc`  change:

``` bash
source ~/.bashrc
```

## Install `liblsb` (**EULER & DCO**)

``` bash
cd /tmp && wget https://spcl.inf.ethz.ch/Research/Performance/LibLSB/liblsb-0.2.2.tar.gz
tar xvf liblsb-0.2.2.tar.gz && rm liblsb-0.2.2.tar.gz
cd liblsb-0.2.2
./configure --prefix=`readlink -f ~/liblsb` && make && make install
cd .. && rm -r liblsb-0.2.2

echo "export LIBLSB_PATH=`readlink -f ~/liblsb`" >> ~/.bashrc
```

## Install `boost` (**DCO**)

``` bash
cd /tmp
wget https://dl.bintray.com/boostorg/release/1.68.0/source/boost_1_68_0.tar.bz2
tar jxvf boost_1_68_0.tar.bz2
mv boost_1_68_0 ~/boost
echo "export BOOST_PATH=`readlink -f ~/boost`" >> ~/.bashrc
```

## Install `cmake` (**DCO**)

``` bash
cd /tmp
wget https://cmake.org/files/v3.13/cmake-3.13.0-rc3.tar.gz
tar xvf cmake-3.13.0-rc3.tar.gz && cd cmake-3.13.0-rc3/
./bootstrap --prefix=`readlink -f ~/cmake` && make && make install
echo "export PATH=`readlink -f ~/cmake/bin`:\$PATH" >> ~/.bashrc
```

## Install `Parallel STL` (**all**)

``` bash
cd ~ # Can be /opt for personnal computer, /mnt/team10 for DCO
git clone https://github.com/intel/parallelstl
echo "export PSTL_PATH=\"`pwd`/parallelstl\"" >> ~/.bashrc
```

## Install `tbb` (**all**)

``` bash
FOLDER="~" #/opt for your computer, /mnt/team10 for DCO
TBB_FOLDER="`readlink -f $FOLDER`/tbb2019"

cd /tmp
wget https://github.com/01org/tbb/releases/download/2019_U1/tbb2019_20181003oss_lin.tgz
tar xvf tbb2019_20181003oss_lin.tgz 
mkdir "$TBB_FOLDER" && mv tbb2019_20181003oss/* "${TBB_FOLDER}/"
echo "export TBB_PATH=${TBB_FOLDER}" >> ~/.bashrc
echo "export TBB_DIR=${TBB_FOLDER}" >> ~/.bashrc
```