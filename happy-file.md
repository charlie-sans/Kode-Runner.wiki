files, we've all used them before.

image files, code files, text files etc..

we rely on them to do daily tasks.

resonite supports importing and reading files directly off the users computer but the one main problem is that you can't read the files raw due to how they are setup.

within resonite, the official files are simple visual's that hold a component that's called static binary.
static binary contains the link to the file ether located on the users computer through local:// or from resonites server resdb://

Finite has created a solution. 

a file that can be read from live without having to do any external things!

this file explains the file format for the "happy-file" TM and how to read and write to one.

this is not a replacement for the in game file formats that resonite already has but allows one to use/create projects that can read and write information to these.

---
### how to interface with one
it's simple.
on the root of a happy-file, sits a dynamic variable space.
this space, so long as you know how to use dynamic variables. 
allows you to retrieve the contents of a happy-file.

just search for a variable with one of the types listed below in order of 
<name><type> and then read it. it's that simple.

	Contents<string>
	version_string<float4x4/decimal>
	Characters_of_code<float>
	Lang_ID<string>	

all you have to do is read the Contents string and then you have the contents of the file.
the name of the object is the name of the file for convenience, and the lang ID is the extention with the dot or " . "  character
