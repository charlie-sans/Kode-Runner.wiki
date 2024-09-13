within the project management system, loads of json strings get passed through the server at one.

since json is very horrible in resonite, currently we are only sending it one way to the server and maybe one day we send json to the client.

the project management system heavily relies on json for it's black magic that it uses to create files and run them.

the json for the PMS spec version 1.2 goes as follows.

```json
{{
    "PMS_System": "1.2.0",
    "Project_Name": "{0}",
    "Main_File": "{1}",
    "Project_Build_Systems": "{2}",
    "Project_Output": "{3}",
    "Run_On_Build": "{4}",
    "Project_Use_Multiple_Build_Systems": "{5}",
    "CodeRunner-includes": "{6}",
    "compiler-arguments": "{7}",
    "Debug_enabled": "{8}",
    "Description": "{9}"
}}
```
i've provided the json as a ready to use format string for CSharp and resonite if needed.
though, most of these are not needed for a simple implementation of the PMS format.

to be fair, you really only need to accept these:
```json
{{
	"PMS_System": "1.2.0",
    "Project_Name": "{0}",
    "Main_File": "{1}",
    "Project_Build_Systems": "{2}",
    "Project_Output": "{3}",
    "Run_On_Build": "{4}"
}}
```
to even be able to use the system with minimal functionality.

now, the thing that i want to put out there is

****==never== change the version tag to something higher than the client or at all for the matter****
because it will break the client server interaction and cause issues for you and others

at this point, changing anything that might sound like a bad idea to change without good reason will almost certainty break things

because who doesn't like broken things?

