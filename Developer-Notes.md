While on the face this project delivers an enhanced version of the Windows tree.exe console command,
it also serves the purpose of demonstrating:

1. Directory iterator that is light weight yet offers several enhanced features.  Written in C#.
2. Demonstrating the usage of shared libraries in Visual Studio project.
3. Pseudo tree view control for web pages.  Written in HTML/JavaScript.

###Directory Iteration

Program requirements often include the requirement to visit all directories contained within a directory down to the lowest level.  An iterator provides an ideal solution to this task.  The iterator may return the full path of each directory or perhaps DirInfo instances.  Such an approach is adequate in most scenarios but falls short in others such as displaying a directory tree.

The basic iterator provided here is called DirScanner.&nbsp; It is a lightweight class that returns a stack of DirLocation instances.&nbsp; Each DirLocation instance provides DirInfo instances of the parent path along with their positions within that level.

This stack is defined nested within its node class as DirLocation.Nodes.
Nesting was chosen because a non-nested solution would require fields of DirLocation to be exposed as internal rather than private.
An accessibility of internal makes the member visible to not only all classes within the same assembly.
With a shared project as implemented here, this will expose internal members to all classes in the importing project.
This would violate the encapsulation principle of object oriented programming.

This basic directory iteration can be accomplished with the contents of the DirScanner.cs source file alone.
The other source files in the FullSys library are for supporting the specific needs of the tree2 application.

###Shared Libraries

Visual Studio 2015 added the ability to add a new project of type Shared Project.
Using a shared project for a library eliminates an additional .dll file and combines the library into the referencing assembly.

#### Pros:
* Removing additional .dll files eliminates the issue of mismatched libraries to executables
and greatly improves the portability of applications.
* Applications such as tree2.exe can be copied as a single file with and executed without being concerned with the PATH variable.
* A shared library is compiled to the version of .NET of the referencing assembly rather than being tied to a single version.
This improves reuse of the source code.

####Cons:
* Libraries that rely on the internal access modifier to hide members from consuming libraries
will have those members exposed to consuming projects since both will reside in the same assembly.
* Test projects cannot reference a shared library.
To solve this issue an additional concrete library must be created and referenced by the test library.
* Shared libraries cannot include a class diagram.
Again, a concrete library that references the shared library solves this issue.
* When compiling to different versions of .NET increases the complexity of the library.
This is especially true when consumers may target either .NET full or .NET core.

###Pseudo-TreeView Control

Tree2 has the capability to generate a web page.
Do this by redirecting the generated HTML content to a file with the extension of .html (or .htm).
The web page will function much like the folder control of a typical file manager.

This control-like behavior is simulated with nested divisions that are selectively shown or hidden when the user presses the buttons.
