This page describes conventions for stream data location.

# Data location

A stream (= image stream) may reside in the following locations:

- [LOCALMEM] local process memory 
- [SHAREMEM] system shared memory .. which may itself be a link to another shared memory
- [CONFFITS] fits file in conf: a file ./conf/shmim.<stream>.fits, which may itself be a link to another FITS file 
- [CONFNAME] name of fits file configuration: a file ./conf/shmim.<stream>.fname.conf contains the name of the disk file to be loaded as the stream, relative to current running directory

Per convention, [LOCALMEM] is downstream and [CONFNAME] is upstream.

[Data policy](https://github.com/milk-org/CommandLineInterface/blob/dev/doc/Files/DefaultStreamDataLoadPolicy.png)

# Loading policy

The default policy is to first look for the stream in LOCALMEM, and proceed upstream until found.

Once source location is found, the downstream locations are updated. For example: search[LOCALMEM]; search[SHAREMEM]; find[CONFFITS]->update[SHAREMEM]->update[LOCALMEM]

 

# Scripts

Important scripts (should be in PATH): 
- milkstreamlink  : build sym link between streams
- milkFits2shm    : smart loading/updating of FITS to SHM
 
loading CONF to SHM must use script milkFits2shm

