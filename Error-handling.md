This page will be moved to documentation when finalized

Inspired from [these recommendations](https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=87151977), and [this presentation](https://resources.sei.cmu.edu/asset_files/Presentation/2016_017_101_484207.pdf).

# Background

As a general practice, functions should success or error code when possible, but for small functions (example: computing a cosine), it is more convenient to return the result of the computation. 

In-band error indicators are bad practice (see links above) and should be avoided whenever possible. One issue with this option is that is makes it impossible to adopt a standard error code shared by all/most function, as a "useful" value is a per-function concept.

Using EXIT_SUCCESS and EXIT_FAILURE for anything else than calls to the exit() function or the return from main() is [bad practice](https://stackoverflow.com/questions/44018554/using-exit-success-failure-as-api-return-value), and does not allow for fine-grained error checking.

Proposed guidelines for developers are provided in this document.



# 1. Functions return value

## Guideline
**Whenever practical: function should return error code, and computation results should returned by pointer**

The function should return a value of type errno_t.
See examples and guidelines [here](https://wiki.sei.cmu.edu/confluence/display/c/ERR02-C.+Avoid+in-band+error+indicators)

~~~
errno_t myfunction(int *returnval);
~~~

Note that errno_t is part of C11's annex K, so it may not be supported by all compiles. Add the following code 

~~~
#ifndef __STDC_LIB_EXT1__
typedef int errno_t;
#endif
~~~

Functions that return an error code would be clearly identified by the errno_t return type:

~~~
errno_t computecosine_returnscode(float inputval, float *returnval);   // returns error code
float   computecosine_returnserrc(float inputval);                     // returns computation result
~~~

## Error codes

Error codes should be included in CLIcore.h, as follows:

~~~
#define RETURN_SUCCESS       0 
#define RETURN_FAILURE       1   // generic error code
#define RETURN_MISSINGFILE   2  
~~~



# 2. Tracing errors, DEBUG mode

Practices:

- NDEBUG used to control assertions
- Use DEBUG_TRACEPOINT macro to insert test points
- When an error cannot be handled, call abort()

## 2.1. Compiling with debug options

	cd _build
	rm CMakeCache.txt
	make clean
	# add additional cmake options as needed
	cmake -DCMAKE_BUILD_TYPE=Debug ..
	sudo make install

The cmake **Debug** build type enables debugging features:

- NDEBUG unset: assert() and DEBUG_TRACEPOINT enabled
- compilation opotions "-Wall -g -O0"



## 2.1. Catching signals

To enable signals catching, the following function is called:

~~~
errno_t set_signal_catching();  // code in CLIcore.c
~~~

This is enabled by default.

Signal catching will make use of test points (see below).


## 2.2. Test points (DEBUG mode)

Test points collect information and store it in data. The corresponding information is included in the exit report written upon abnormal program exit.

~~~
#ifdef NDEBUG || defined(STANDALONE)
#define DEBUG_TRACEPOINT(...)
#else
#define DEBUG_TRACEPOINT(...) do { \
sprintf(data.testpoint_file, "%s", __FILE__); \
sprintf(data.testpoint_func, "%s", __func__); \
data.testpoint_line = __LINE__; \
clock_gettime(CLOCK_REALTIME, &data.testpoint_time); \
sprintf(data.testpoint_msg, __VA_ARGS__); \
} while(0)
#endif
~~~

To use testpoints, compile in DEBUG mode, and then call the  DEBUG_TRACEPOINT macro. The macro should always be called before abort().

~~~
DEBUG_TRACEPOINT("some informative comment");

DEBUG_TRACEPOINT("");  // no comment

if(a<b) {
    DEBUG_TRACEPOINT("a is %f, should be less than %f", a, b);
    abort();
}

~~~



# 3. Testing return value of standard functions

Always test return value of std functions

The following error handling functions in 00CORE.h can be used:
 
~~~{.c}
printERROR(const char *file, const char *func, int line, char *errmessage);
printWARNING(const char *file, const char *func, int line, char *warnmessage);
~~~
Note: printERROR will exit code, printWARNING will issue warning and continue

A few examples are provided here.

## fscanf()

~~~{.c}
int fscanfcnt;

fscanfcnt = fscanf(fp, "%s", streamfname);
if(fscanfcnt == EOF) {
    if(ferror(fp)) {
        perror("fscanf");
    } else {
        fprintf(stderr, "Error: fscanf reached end of file, no matching characters, no matching failure\n");
    }
    return RETURN_FAILURE;
} else if(fscanfcnt != 2) {
    fprintf(stderr, "Error: fscanf successfully matched and assigned %i input items, 2 expected\n", fscanfcnt);
    return RETURN_FAILURE;
}
~~~


## system()

~~~{.c}
if(system("ls") != 0) {
	printERROR(__FILE__,__func__,__LINE__, "system() returns non-zero value");
}
~~~

## sprintf()

~~~{.c}
if(sprintf(name, "image1", loop)<1) {
    printERROR(__FILE__, __func__, __LINE__, "sprintf wrote <1 char");
}
~~~

## malloc()

~~~{.c}
farray = (float*) malloc(sizeof(float)*10);
if(farray == NULL) {
	printERROR(__FILE__, __func__, __LINE__, "malloc returns NULL pointer");
}
~~~

## fopen()

~~~{.c}
fp_test = fopen("testfile.log", "w");
if(fp_test == NULL) {
	printERROR(__FILE__, __func__, __LINE__, "Cannot open file testfile.log");
}

~~~