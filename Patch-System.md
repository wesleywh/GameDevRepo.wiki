This is a ready to implement patch system complete with the following:
* Version checking
* URL Content Checking
* Downloading files
* Patch File Generation (Delta Files)
* Apply Patches

This is written as a namespace exposing certain variables and API.

To include to your code add the following:


`using WesLibraries;`<br/>
`PatchSystem patch = new PatchSystem();`<br/>
`patch.<variable or api>`<br/>

----
Note: This was originally retrieved from here: https://github.com/OctopusDeploy/Octodiff

Simply amazing stuff. This was originally written for .Net 4 but Unity only supports .Net 2. For this reason a conversion process is still underway and warning messages will occur until these are resolved.