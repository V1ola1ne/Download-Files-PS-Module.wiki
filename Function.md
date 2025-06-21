# Invoke-FileDownload

## Parameters

### link

This is the Link from which you want to Download.\
This is the first Mandatory Parameter and also accepts Pipeline Inputs.\
`-link` is an `[array]` object, so you can specify multiple links\
and take true advantage of the Thread-Job functionality.

### DownloadDirectory

This is the Directory to which you want to Download.\
This is the second Mandatory Parameter.\
`-DownloadDirectory` is a `string` object.\
You may only Download to a single directory, with one command,\
as an implementation with multiple directory would currently be\
to complicated and has no real use case.\

### UnZip

Using This Parameter, any File with the `.zip`file Extension
will be unpacked upon Download.\
This is a seperated option, because some Operations reqiure, that you\
only download a zipped archive, without extracting it.

### DownloadFile

Specifes a file name if the link is to complex to extract a file\
Name from, or you want to use custom Names.\
Using `-DownloadFile` makes the Script a lot more resilient,\
and almost always execute correctly.\
Note that Name assignment follows the link indexes.\
if you have two links, but only one Name, be sure to move the link\
that you want to assign the name to, to the first position.\
(this behavior could be changed in the future)\

## Class

The Class [DownloadFile]() is defined within the function itself.\
This is a remnant from earlier versions where this was necessary to\
only export the function for usage.\
With the introduction of the Module Manifest, this should be obsolete.