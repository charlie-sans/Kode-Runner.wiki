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

## understanding how Kode works.
With kode(yes that's the desks actual name) writing files inside resonite require a but of information located at the top of the file.

since the way the PMS System is laid out, we need to prefix our file with some information regarding what the name of the file and project it is.

in C and respective languages that use `/* */` for multi-line strings, we can write:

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
---

## kode and it's add-ons.

within resonite, since it's a ever expanding community of builders and creators everywhere on the platform.
sometimes having a theme or a gizmo stick around for too long of a time can get quite annoying.

that's why kode supports add-ons and allows themes!

inside the contents of kode lies a section called extra, this "folder" or slot list contains a section called api. it doesn't contain alot at the moment but it does have some helpful functions you can hook onto. 
later on i want to expose the config variables to people ether via tags or varibles.

