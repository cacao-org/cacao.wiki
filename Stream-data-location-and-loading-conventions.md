This page describes conventions for stream data location.

# Data location

A stream (= image stream) may reside in the following locations:

- [a] LOCALMEM local process memory 
- [b]-SHAREMEM system shared memory .. which may itself be a link to another shared memory
- [c]-CONFFITS fits file in conf: a file ./conf/shmim.<stream>.fits, which may itself be a link to another FITS file 
- [d]-CONFNAME name of fits file configuration: a file ./conf/shmim.<stream>.fname.conf contains the name of the disk file to be loaded as the stream, relative to current running directory

Per convention, [a] is downstream and [d] is upstream

