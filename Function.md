# Invoke-FileDownload

## Parameters

### link

This is the Link from which you want to Download.\
<br/>
This is the first Mandatory Parameter and also accepts Pipeline Inputs.\
<br/>
`-link` is an `[array]` object, so you can specify multiple links\
and take true advantage of the Thread-Job functionality.

### DownloadDirectory

This is the Directory to which you want to Download.\
<br/>
This is the second Mandatory Parameter.\
<br/>
`-DownloadDirectory` is a `string` object.\
<br/>
You may only Download to a single directory, with one command,\
as an implementation with multiple directory would currently be\
to complicated and has no real use case.\

### UnZip

Using This Parameter, any File with the `.zip`file Extension\
will be unpacked upon Download.\
<br/>
This is a seperated option, because some Operations reqiure, that you\
only download a zipped archive, without extracting it.

### DownloadFile

Specifes a file name if the link is to complex to extract a file\
Name from, or you want to use custom Names.\
<br/>
Using `-DownloadFile` makes the Script a lot more resilient,\
and almost always execute correctly.\
<br/>
Note that Name assignment follows the link indexes.\
<br/>
if you have two links, but only one Name, be sure to move the link\
that you want to assign the name to, to the first position.\
(this behavior could be changed in the future)\

## Class

The Class [DownloadFile](https://github.com/V1ola1ne/Download-Files-PS-Module/wiki/Class) is defined within the function itself.\
<br/>
This is a remnant from earlier versions where this was necessary to\
only export the function for usage.\
<br/>
With the introduction of the Module Manifest, this should be obsolete.

### Why even use a class?

Doing the same or Similar Tasks in Powershell over and over again can lead to Performance regressions.\
<br/>
By simplifying similar actions into a class, they only need to be created once, but can be called multiple times.\
The same basic concept applies to functions.

### why not use Functions?

Creating a function for each Operation would have been a waste of resources, as creating two classes for basically\
the same operations, with only slightly different tasks, would have a greater calling cost, than a single class
They also have an inherent management Problem, because, even though they are basically Part of the same thing, they
need to be defined separately.

## Operation

To execute, the `Microsoft.Powershell.ThreadJob` module must be installed\
if it is not, the Module will not import.\
<br/>
First the Script Imports the `Microsoft.Powershell.ThreadJob` module into the current Scope to ensure Operation,\
when the Module is installed.\
<br/>
Then the function manages all necessary Information for Execution of the [DownloadFile] Class.\
<br/>
File Names and the necessary paths are generated, and then applied to the class Methods.\
<br/>
After that, the module will wait for execution of all Jobs and suppress all output, generated, by waiting for them.

### Name Management

Using regular Expressions and simple `if () {}` clauses, together with the .IndexOf() method of Arrays, I was able to\ massively reduce the script complexity and get usable output, with just a few lines.\
<br/>
To create the Paths the `-Join` Operator was used.\
<br/>
Using the `-Join` Operator is the fastest way to merge Multiple Strings together, if you know how to do it.\