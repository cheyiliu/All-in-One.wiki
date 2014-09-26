# Preface
I recommend the following command to compile a source file:
```
$ gcc -Wall -Wextra -O2 -g -o snippet snippet.
```
This compiles the source file snippet.c into the executable binary snippet, enabling
many warning checks, significant but sane optimizations, and debugging. 

# Chapter 1 Introduction and Essential Concepts
* System calls (often shorted to syscalls)
are function invocations made from user space—your text editor, favorite game, and so
on—into the kernel (the core internals of the system) in order to request some service
or resource from the operating system. System calls range from the familiar, such as
read( ) and write( ), to the exotic, such as get_thread_area( ) and set_tid_address( ).

* The C library (libc) is at the heart of Unix applications. Even when you’re programming
in another language, the C library is most likely in play, wrapped by the higher-level
libraries, providing core services, and facilitating system call invocation.

* The C Compiler 
In Linux, the standard C compiler is provided by the GNU Compiler Collection (gcc).

* APIs and ABIs 
  * An API defines the interfaces by which one piece of software communicates with
another at the source level. It provides abstraction by providing a standard set of
interfaces—usually functions—that one piece of software (typically, although not necessarily, a higher-level piece) can invoke from another piece of software (usually a
lower-level piece).
   It is common to call an API a “contract.” This is not correct, at least in the legal sense
of the term, as an API is not a two-way agreement. The API user (generally, the
higher-level software) has zero input into the API and its implementation. It may use
the API as-is, or not use it at all: take it or leave it! The API acts only to ensure that if
both pieces of software follow the API, they are source compatible; that is, that the
user of the API will successfully compile against the implementation of the API.

  * an ABI defines the low-level binary inter-
face between two or more pieces of software on a particular architecture. It defines
how an application interacts with itself, how an application interacts with the kernel,
and how an application interacts with libraries. An ABI ensures binary compatibility,
guaranteeing that a piece of object code will function on any system with the same
ABI, without requiring recompilation.
ABIs are concerned with issues such as calling conventions, byte ordering, register
use, system call invocation, linking, library behavior, and the binary object format.
The calling convention, for example, defines how functions are invoked, how argu-
ments are passed to functions, which registers are preserved and which are mangled,
and how the caller retrieves the return value.
 
* Standards
xxx

* Concepts of Linux Programming
  * Files and the Filesystem
  * Processes
  * Users and Groups
  * Permissions
  * Signals
```
Signals are a mechanism for one-way asynchronous notifications. A signal may be
sent from the kernel to a process, from a process to another process, or from a pro-
cess to itself. Signals typically alert a process to some event, such as a segmentation
fault, or the user pressing Ctrl-C.
``` 
  * Interprocess Communication
  * Headers
  * Error Handling

# CHAPTER 2 File I/O
 * Opening Files
```
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
int open (const char *name, int flags);
int open (const char *name, int flags, mode_t mode);

int fd;
fd = open ("/home/kidd/madagascar", O_RDONLY);
if (fd == -1)
/* error */


```
 * The creat( ) Function
```
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
int creat (const char *name, mode_t mode);

int fd;
fd = creat (file, 0644);
if (fd == -1)
/* error */

is identical to:
int fd;
fd = open (file, O_WRONLY | O_CREAT | O_TRUNC, 0644);
if (fd == -1)
/* error */

```
* Reading via read( )
```
#include <unistd.h>
ssize_t read (int fd, void *buf, size_t len);
```
* Writing with write( )
```
#include <unistd.h>
ssize_t write (int fd, const void *buf, size_t count);
```

* Synchronized I/O
  * fsync( ) and fdatasync( )
  * sync( )

TODO