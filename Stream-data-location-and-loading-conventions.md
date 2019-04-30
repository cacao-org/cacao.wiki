This page describes conventions for stream data location.

# Data location

A stream (= image stream) may reside in the following locations:

- [LOCALMEM] local process memory 
- [SHAREMEM] system shared memory .. which may itself be a link to another shared memory
- [CONFFITS] fits file in conf: a file ./conf/shmim.<stream>.fits, which may itself be a link to another FITS file 
- [CONFNAME] name of fits file configuration: a file ./conf/shmim.<stream>.fname.conf contains the name of the disk file to be loaded as the stream, relative to current running directory

Per convention, [LOCALMEM] is downstream and [CONFNAME] is upstream.

