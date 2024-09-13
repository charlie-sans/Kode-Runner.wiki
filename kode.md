# Kode

kode, one of the important pieces of kode-runner.
this provides the in-game side's implementation for the client and supports the PMS(Project Management System) plus other features of the protocol.

with Kode, you can write any of the supported programming languages and run them from resonite.

currently supported languages can be found [here](supported_languages.md)


----
## how to use the client.

it's simple!
just start the server, connect Kode to the server using the purple button and you can start coding!

here's some examples of how to run code in kode-runner!

```python
"""
File_name: main.py
Project: test
"""
print("hello world")
```

that's a python example, in something like Fortran it would be 
```fortran
!File_name: main.f90
!Project: test

program hello
  ! for some reason, fortran uses an exclamation mark as it's comment and it has no block comments.
  print *, 'Hello, World!'
end program hello
```
i spent an hour working on fixing up Fortran compatibility so that it wouldn't scream at you when trying to save the file.

currently, being able to send input into the game is not available at the moment due to some issues with the client server connection.

---
## how the client does what it does

within resonite, we have this thing called a websocket. 
you can think of it like a phone call with your ISP.
one side hosts a "web socket server" and another one has a "client" or "phone"

the phone dials the ISP or connects to the "websocket server" and asks for a endpoint.

endpoints could be something like
- /cat
- /home
- /house/whereismymargreta
- /Kode/documentation

With Kode (yes that's the desks actual name) writing files inside resonite require a bit of information located at the top of the file.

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

```
from there, you can then send the contents to the server which will in turn read these variables and put the files into the respective places
---
## kode and it's add-ons.

within resonite, since it's a ever expanding community of builders and creators everywhere on the platform.
sometimes having a theme or a gizmo stick around for too long of a time can get quite annoying.

that's why kode supports add-ons and allows themes!

inside the contents of kode lies a section called extra, this "folder" or slot list contains a section called api. it doesn't contain alot at the moment but it does have some helpful functions you can hook onto. 
later on i want to expose the config variables to people ether via tags or varibles.

