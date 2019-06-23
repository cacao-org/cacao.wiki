This page describes conventions for stream data location.

# Data location

## Directories

Configuration data related to streams is in local directory ./conf
Note that this is separate from parameters that are part of the function parameter structures, stored in directory ./fpsconf/ 

## Stream location

A stream (= image stream) may reside in the following locations:

- [LOCALMEM] local process memory 
- [SHAREMEM] system shared memory .. which may itself be a link to another shared memory
- [CONFFITS] fits file in conf: a file ./conf/shmim.streamname.fits, which may itself be a link to another FITS file 
- [CONFNAME] name of fits file configuration: a file ./conf/shmim.streamname.fname.conf contains the name of the disk file to be loaded as the stream, relative to current running directory

Per convention, [LOCALMEM] is downstream and [CONFNAME] is upstream.

[[https://github.com/milk-org/CommandLineInterface/blob/dev/doc/Files/DefaultStreamDataLoadPolicy.png]]

# Loading policy

The default policy is to first look for the stream in LOCALMEM, and proceed upstream until found.

Once source location is found, the downstream locations are updated. For example: search[LOCALMEM]; search[SHAREMEM]; find[CONFFITS]->update[SHAREMEM]->update[LOCALMEM]

 

# Implementation

## Scripts (should be in PATH)

### milkStreamLink  : build sym link between streams

Establishes a stream sym link from TARGET=sourcestream to LINKNAME=streamname.
Reads conf/streamlink.streamname.name.txt to identify source stream.
- Create /milk/shm/streamname.im.shm that points to /sourcestream.im.shm
- Runs milk, connects to streamname and writes its size to ./conf/streamlink.streamname.imsize.txt

### milkFits2shm    : smart loading/updating of FITS to SHM

loading CONF to SHM must use script milkFits2shm
