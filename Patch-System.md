This is a ready to implement patch system complete with the following:
* Version checking
* URL Content Checking
* Downloading files
* Patch File Generation (Delta Files)
* Apply Patches

This is written as a namespace exposing certain variables and API.

To include to your code add the following:

<div style="border: 5px solid gray;">
`using WesLibraries;`<br/>
`PatchSystem patch = new PatchSystem();`<br/>
`patch.<variable or api>`<br/>
</div>