version 0.1.0:
* initial implementation.
* server uses exec() from python with the user sending files from the client through post requests.
version 0.2.1:
* seccond version of the server implements websockets because post requests suck ass for programs
* color terminal with no colors because it was broken
* ui updates with a different terminal.
* at this stage it's called code-executor till a few versions later.

version 0.2.5:
* third version of code-executor. version keeps going up randomly due to test builds being counted as releases for some reason.
* added saving of files to resonites file format but it's a dynamic varible instead.
* users can load files into the editor.

version 1.0:
*  new theme, simple office desk.
* new name, coderunner. employing todays code/runner client and server naming scheme.
* new programming languages are supported. C++, python, javascript.
* errors for when the individual sockets crash for each programming language.

version 1.1:
* fixed issues related to the desk failing to render due to materials being cleared due to headless clearing materials.
* added support for csharp which in later versions became unstable and broke due to refactoring the server for the 25th time.
**