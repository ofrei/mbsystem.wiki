Welcome to the mbsystem wiki!

Installation procedure for mbsystem is described [here](http://www.ldeo.columbia.edu/res/pi/MB-System/html/mbsystem_how_to_get.html#MB-get). Some things did not work for me, so I created this repository that contains few small [fixes](https://github.com/ofrei/mbsystem/commit/b247f684275a73a9b0c0f5cb19df40e6fe1acb0b) on top of `mbsystem-5.5.2263`. To install `mbsystem` as docker container:
```
docker pull ofrei/mbsystem
docker run -t -i ofrei/mbsystem
```
See `/mbsystem` and `/gmt` folders. `gmt` should be installed to `/opt/gmt`.

The ``mbsystem`` docker image was created with the following `Dockerfile`
```
FROM ubuntu
MAINTAINER Oleksandr Frei <oleksandr.frei@gmail.com>

RUN dpkg --add-architecture i386
RUN apt-get update -y
RUN apt-get install -y wget
RUN apt-get install -y xorg-dev 
RUN apt-get install -y libxm4:i386 libuil4:i386 libmrm4:i386 libxm4 libuil4 libmrm4 
RUN apt-get install -y libmotif-common libmotif-dev libgl1-mesa-dev libglu1-mesa-dev 
RUN apt-get install -y mesa-common-dev libfftw3-3 gfortran libfftw3-dev 
RUN apt-get install -y libnetcdf-dev netcdf-bin libproj9 libproj-dev gdal-bin libgdal-dev 

# RUN apt-get install -y gmt gmt-dcw gmt-gshhg                          # this doesn't work for mbsystem; it fails with to find gmt.h
# Follow http://gmt.soest.hawaii.edu/projects/gmt/wiki/BuildingGMT
RUN apt-get install -y subversion cmake
RUN mkdir /gmt && cd /gmt && wget ftp://ftp.soest.hawaii.edu/gshhg/gshhg-gmt-2.3.6.tar.gz && tar xvzf gshhg-gmt-2.3.6.tar.gz && rm gshhg-gmt-2.3.6.tar.gz
RUN               cd /gmt && wget ftp://ftp.soest.hawaii.edu/dcw/dcw-gmt-1.1.2.tar.gz && tar xvzf dcw-gmt-1.1.2.tar.gz && rm dcw-gmt-1.1.2.tar.gz
RUN cd /gmt && svn checkout svn://gmtserver.soest.hawaii.edu/gmt5/trunk gmt5-dev && cd /gmt/gmt5-dev && export CMAKE_INSTALL_PREFIX=/opt/gmt && export GSHHG_ROOT=/gmt/gshhg-gmt-2.3.6 && export DCW_ROOT=/gmt/dcw-gmt-1.1.2 && mkdir build && cd build && cmake .. && make && make install

# RUN wget ftp://ftp.ldeo.columbia.edu/pub/MB-System/MB-System.tar.gz && tar xvzf MB-System.tar.gz && rm MB-System.tar.gz
RUN apt-get install -y git
RUN git clone https://github.com/ofrei/mbsystem.git && cd /mbsystem && chmod 777 ./configure && ./configure && make && make install
```