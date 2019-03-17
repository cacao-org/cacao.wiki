This page will be moved to documentation when finalized

Inspired from [these recommendations](https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=87151977), and [this presentation](https://resources.sei.cmu.edu/asset_files/Presentation/2016_017_101_484207.pdf).

# Function Return Values

We currently have inconsistent return values for functions. 

- something useful (image ID, pointer)
- a value that can either be a useful number (image ID) or indicate an error (-1). This is referred to as an In-Band Error Indicator.
- integer value 0 
- EXIT_SUCCESS or EXIT_FAILURE

Each of the three options has its issues and advantages.

As a general practice, we should return an success or error code when possible, but for small functions (example: cosine), we do need to maintain the first option (return result of the computation). 

In-band error indicators are bad practice (see links above) and should be avoided whenever possible. One issue with this option is that is makes it impossible to adopt a standard error code shared by all/most function, as a "useful" value is a per-function concept.

Using EXIT_SUCCESS and EXIT_FAILURE for anything else than calls to the exit() function or the return from main() is [bad practice](https://stackoverflow.com/questions/44018554/using-exit-success-failure-as-api-return-value), and does not allow for fine-grained error checking.

I propose the following guidelines.

## Whenever practical: function should return error code, and computation results should returned by pointer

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
#define ERRCODE_SUCESS        0 
#define ERRCODE_FAILURE       1   // generic error code
#define ERRCODE_MISSINGFILE   2  
~~~


