# code

code, one of the important pieces of coderunner.
this provides the in-game side's implementation for the client and supports the PMS(Project Management System) plus other features of the protocall.

with code, you can write any of the supported programming languages and run them from resonite.

currently CodeRunner supports the following programming languages for execution:
- make / cmake for C/C++/Fortran respectively
- Java for Java programs
- Python for Python scripts
- Ruby for Ruby scripts
- Perl for Perl scripts
- PHP for PHP scripts
- lua for Lua scripts
- Go (golang)
- bash for shell scripts
- node for JavaScript
- g++ for C++
- rustc for Rust
- mono for C# programs


all build system names here are case sensitive.

----

in order to get started writing code for coderunner, we must first start a multiline comment containing some key infomation.

in C and respective languages that use `/* */` for multiline strings:

```c
/*
File_name: <name of file>
Project: <name of project>
*/
```

and in python that will be:
```py
"""
File_name: <name of file>
Project: <name of project>
"""
