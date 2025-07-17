# Questions

### What Powershell Version do I need?

You should be able to use either PowerShell Core (ie. PowerShell 7<), or PowerShell for Windows (ie. PowerShell 5.0/5.1)\
You can try to use this with older PS Versions, however the module was not designed for it and may run into errors if PowerShell\
Components are not available.

### Why is this only the almost fastest way to download files via PowerShell?

This is because the module integrates some management and also sets-up a class inside its function.\
All of this introduces a small extra cost, which in turn slows down the download times a bit.\
By just using the Download portio of the module, you may be able to decrease the download times a bit.\
But keep in mind, that I was really focused on efficient execution, when writing this module and that,\
you the speed increase may be almost negligable


### When should I use this module over Invoke-WebRequest?

If you have set your processor-scheduling under "Advanced-System-Settings/Advanded/Performance/Settings/Advanced" to optimize for Programs. Or,\
if you have more than one File, that you want to download simultaneously.\