# Kode

kode, one of the important pieces of coderunner.
this provides the in-game side's implementation for the client and supports the PMS(Project Management System) plus other features of the protocol.

with Kode, you can write any of the supported programming languages and run them from resonite.

currently supported languages can be found [here](supported_languages.md)


----
## how to use the client.

it's simple!
just start the server, connect Kode to the server using the purple button and you can start coding!

in order to have your code file be read and sent to the server, all you have to do is write a comment or block comment at the top of the file containing 2 different things:
1. File_name
2. Project_name

make sure to use a colon followed by a space like these examples:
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

currently, being able to send input into the game is not availabe at the moment due to some issues with the client server connection.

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
- /kode/documentation

