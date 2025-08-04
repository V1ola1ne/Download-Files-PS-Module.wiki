# DownloadFile

**How does it Work?**

**In the current Version (pre 1.0.4) the Class again consists of two Methods which do essentialy the same\
the Only difference is, that one Version does use Thread-Jobs and the other does not**

**In 1.0.2 the Class got reduced to a single method, which now also includes the name selection**

inside this class are currently two methods, which both accept the same parameters\
Calling the function and providing bot Parameters executes all tasks within the methods.

## Method 
### ***FileDownload**()

Method-Type:\
`static`

return Object-Type:\
`object`\
<br/>
Parameter:\
`[string]uri`\
`[string]DownloadPath`\
`[string]FileName`\
`[bool]uzip`\
`[array]def`

complete Method:\
`static [object] *FileDownload([string]$uri, [string]$DownlaodPath, [string]$FileName, [bool]$uzip, [array]$def)`

Calling this method creates a new Threaded-Job, which starts a Web-Request and is then returned, outside of the class\

**How exactly does the Method work?**

First a Thread-Job gets created, which immediately is assigned as the return value (**This part is missing from the Unthreaded Version.**)
<br/>

 `return Start-ThreadJob {}`
<br/>

The the Method Parameters are assigned to the Job
<br/>

`$uri = $Using:uri`<br/> 
`$DownloadDirectory = $Using:DownloadDirectory`<br/>
`$tmp = $Using:tmp`<br/>
`$FileName = $Using:FileName`<br/>
`$UnZip = $Using:uZip`<br/>
`${function:Get-NameFromRequest}, ${function:Get-FileNameFromURI} = $Using:def`<br/>
<br/>

Using the Specified Parameters, a web request is initiated and saved to a variable
<br/>

 `$request = Invoke-WebRequest -Uri $uri`
<br/>
<br/>
With this variable, various informations about the file can be retrieved.<br/>
These are then used the determine the File Type and the File Name.<br/>
<br/>
Some WebRequests, depending on the site providing the file or other factors provide the file name in the Headers and often the File Type<br/>
Using `$request.Headers` these informations can be extracted.<br/>
<br/>
The File type is useful for archive extraction as file extensions are different from each archive type (7z, zip, rar).<br/>
(`.rar` files can not yet be automatically extracted. But implementing this feature would not be hard.)<br/>
<br/>
If a file name is not provided inside the Web Request, the module attempts to extract a file from the provided URI.<br/>
**A provided File name via the `-DownloadFile` Parameter always has priority over the File Name found in the Web Request.**<br/>
<br/>
After a File Name was determined the Download Path gets created from the specified Directory and the determined File Name.<br/>
In the next step a File is created and the Contents of the Web Request get written to it.<br/>
If the File does not contain plain Text, and is provided in Byte Format, this will be written.<br/>
The way I implemented it, currently seems to be the only way that allows for archive Files like Zips to still be working.<br/>
<br/>
After that, the module checks if the `-UnZip` Parameter was used and uses the File Type to determine which compressed archive Type is used.<br/>
in the Last steps the Module attempts to extract the Archive file and after that deletes the no longer needed archive. (This could be changed so that<br/>
the Archive stays available.


***

### Why use a Threaded-Job?

Using a Threaded-Job can increase your Download Speed by at-least 10x and make your Download Adjacent to your connection Speed.\
<br/>
However this will only work, when requesting a file Download, over Network.\
<br/>
Using this Method with Plain-Text web request, will do nothing for your request times, and even slow them down.\
For more information see [Thread-Job](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_thread_jobs?view=powershell-7.5)

***
