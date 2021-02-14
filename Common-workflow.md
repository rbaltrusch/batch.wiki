# Common workflow

This page describes common batch commands that any developer should want to know while traversing the command line. In particular, the following commands will be covered:
- cd
- dir
- echo
- set

## cd

The *cd* command allows one to change the current directory in the command window. The current directory is usually shown at the start of each line in the command window.

To change to any directory, one can use the following formulation:
```batch
cd directory
```

When the directory contains spaces, the code above will throw an error and one should instead wrap the directory in quotes:
```batch
cd "directory"
```

Note that the directory specified may be a path relative to the current directory, or an absolute directory. As the command window maintains a separate current path for each drive, one must use the following if the absolute directory specified is found on another drive than the current drive:
```batch
cd /d "directory"
```

Two special relative directory strings are . and .., which stand for the current and parent directory, respectively. For example, the following command changes the current directory to its parent directory:
```batch
cd ..
```


## dir

The *dir* command lists the contents of a directory. A plain dir, as below, will list the contents of the current directory, including folders and files (excluding subdirectory contents) and file information such as edit date and file size.
```batch
dir
```

One may optionally specify a directory and *dir* will list the contents of the specified directory. As with *cd*, the specified path can be relative or absolute and must be wrapped in quotation marks if it contains spaces:
```batch
dir "directory"
```

To strip the extra information provided and only show the file and folder names, one may use the /b switch as in the two variations below:
```batch
dir /b
dir /b "directory"
```

To show contents of the specified folder and all of its subfolders, the /s switch may be specified, as below:
```batch
dir /s
```


## echo

*Echo* outputs text and variable contents to the console. If desired, this may be redirected to be written or appended to files.

The example below first outputs a plain string "hello world" to the console, then outputs the contents of the USERNAME variable (one of the system variables), using variable expansion.

```batch
echo hello world
echo %USERNAME%
```

If desired, the text can be redirected to a file. If the file does not exist, it is created in the process.
```batch
echo hello world>hello.txt
```

Note that the redirection operator ( > ) overwrites any previous contents of the specified file. If one wishes to append to the existing contents of the file instead, the >> operator may be used, as below:
```batch
echo hello again>>hello.txt
```


## set

The *set* command is used to initialize new and existing variables, and may also be used to list all variables available in the current scope, including all global Windows environment variables.

The example below initializes the variable called *string* with the contents *hello*:
```batch
set string=hello
```

To access the contents of the variable again, one must use variable expansion, as in the example below. If the variable does not exist, batch does not throw an error and instead interprets the contents of the variable to be empty instead.
```batch
echo %string%
```

To list all currently declared variables and their contents, a plain *set* may be used:
```batch
set
```

One may also filter the list of currently declared variables by specifying a filter string after *set*. The example below filters for any variable name that starts with USER:
```batch
set USER
```

## More details

Any additional details are available directly in the command window using the *help* function on the various commands explained, as below:
```batch
help cd
help dir
help echo
help set
```
