# DEBUG practices

When you detect a curious comportment of a code, a debug session starts. For that, there are a lot a bad and good practices.

## printf-based

This is really the basic approach, it can be fast but not very efficient. If you want to follow this way there are few things to keep in mind

### use stderr instead of stdout

As the stdout is buffered, you application can crash before flushing the stdout buffer. For fast debug, it's safer to you stderr. Alternatively, use fflush(stdout).

### use a macro instead of printf

Finally, when your application is running fine, you spend a while to remove all your debug print. By using a macro, it can help you a lot

For example:

```C
#ifdef DEBUG
#define DEBUG_TRACE(fmt, args...) fprintf(stderr, "[%s@%d]: " fmt "\n", __FILE__, __LINE__, ## args)
#else
#define DEBUG_TRACE(fmt, args...)
#endif
``` 

By defining DEBUG or not, the application will print (or not) the debug information prepended by the file and the line number.

## using a debugger

The standard tool is gdb (GNU Debugger) : https://www.gnu.org/software/gdb/

There are a lot of stuff to write on it, it's really a powerful tool, there are a lot of tutorials on the web. I will write something on basic commands to know later 