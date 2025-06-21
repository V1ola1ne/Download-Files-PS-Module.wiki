# DownloadFile

## How Does it work?

inside this class are currently two methods, which both accept the same parameters
Calling the function and providing bot Parameters executes all tasks within the methods.

## Methods

### **static** [_object_] **FileDownload**([_string_]**$uri**, [_string_]**$DownloadPath**)

Calling this method creates a new Threaded-Job, which starts a Web-Request and is then returned, outside of the class\

***

**How exactly does the Method work?**

1. First a Thread-Job gets created, which immediately is assigned as the return value\
 `return Start-ThreadJob {}`
2. The the Method Parameters are assigned to the Job\
 `$uri = $Using:uri; $DownloadPath = $Using:DownloadPath`
3. Using the Specified Parameters, a web request is initiated and its output is directed to a file\
 `Invoke-WebRequest -Uri $uri -OutFile $DownloadPath`

***

**Why use a Threaded-Job?**

* Using a Threaded-Job can increase your Download Speed by at-least 10x and make your Download Adjacent to your connection Speed.\
However this will only work, when requesting a file Download, over Network.\
Using this Method with Plain-Text web request, will do nothing for your request times, and even slow them down.\

***

### **static** [_object_] **ZipDownload**([_string_]**$uri**, [_string_]**$DownloadPath**)

Calling this method essentially does the same as FileDownload([string]$uri, [string]$DownloadPath).\
Additionally it will also extract an Archive, and delete the Archive File, leaving only the extracted Folder

**Why a seperate Method for Archive Extraction?**

* Downloading and Extracting the Archive is around 1,5x faster, than extracting the Archive outside of the Job.\
This is because, when you are extracting the archive outside of the job, you are not only using the Main Powershell-Thread,\
which is already in heavy use, but you also need to wait for the Job-Object to return, which even if it is fast, takes some\
time. Doing all this work inside the same Job, that was also Downloading the File, is quite a bit faster, because you are\
running outside of the default Powershell-Thread (which means, that you have more ressources Available) and you do not need \
to wait for the Job-Object to return which also cuts down on time cost.\

**Additional Lines**

* `Expand-Archive -Path $DownloadPath -DestinationPath $DownloadPath.replace(".zip", '')`\
 `[System.IO.File]::Delete("DownloadPath")`