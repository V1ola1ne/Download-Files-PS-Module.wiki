## Why does this work? / Why is this necessary?

I am not entirely shure yet, but I believe it has something to do, with how Windows handles Thread-Scheduling and Background Tasks.

### This is how I currently think it works:
\
When using `Invoke-WebRequest`, through the Powershell, the actual download process is handled like a background task.\
Because Powershell is so closely tied to the Operating System, changes in the scheduling have a bigger impact.\
When Scheduling Priority is set to Programs, the Single Thread, no which Powershell runs is used in such a way, that the Program\
itself runs faster, but all background tasks tied to this specific process have less processing power, which in turn means, that\
the download takes longer.\
\
When you Using a Thread-Job, you essentially create a new iteration of Powershell, on a different thread from the original instance.\
Doing this, allows more Processing Power to be allocated the actual download process.\
\
Setting your Scheduling priority to background tasks, frees up more resources for background operations inside a Powershell instance,\
which in turn increases Download speeds and actually slows down the Thread-Job operation, because now it is more costly to create a new
program instance. Which means, that Job creation time is now more significant, than it was before.\
\
Base cost of Creating a threaded Job, when the scheduling priority is set to Background Tasks is around 2 Seconds.\
This means, that Downloads from a threaded Job would be 2 seconds slower, than direct file downloads.\
If you set your task scheduling to background tasks you may find yourself using this module less frequently as its use case will be a lot more restricted. It then only makes sense to use this, when you want to download multiple files at once, which is still faster
