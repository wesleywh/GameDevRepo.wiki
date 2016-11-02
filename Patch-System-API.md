####How to use
`using WesLibraries;`<br/>
`PatchSystem patch = new PatchSystem();`<br/>
`patch.InitializeVariables();`

###Here is a list available API calls

Function | Returns | Description
--- | --- | ---
[InitializeVariables()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.InitializeVariables) | nothing | This is used to simply initialize your starting variable to their correct values.
[downloadFromURL()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.downloadFromURL) | nothing | Downloads contents from a url link to a desired save location.
[getResponseFromURL()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.getResponseFromURL) | string | This will get the contents from a url and return it as a string.
[GetLocalVersion()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.GetLocalVersion) | string | Reads your designated local "version" file and returns it's contents.
[generateProjectPatches()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.generateProjectPatches) | nothing | Scans project and generates delta files. It optionally will save all files to a desired location.
[generateSignatureFile()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.generateSignatureFile) | "Success" or Error Message | Generates a "signature" file used to later generate delta files.
[generateDeltaFile()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.generateDeltaFile) | "Success" or Error Message | Generates a delta file based of previously generated signature file.
[applyPatch()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.applyPatch) | "Success" or Error Message | Applies the delta file to a target file. Essentially updating it to the new file. Appends a ".new" to the updated files (does not delete the old file)
[removeOldFiles()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.removeOldFiles) | "Success" | Removes all *.delta and *.sig files from a directory. Also replaces all files with their similar named *.new files.
[CheckForUpdates()](https://github.com/wesleywh/GameDevRepo/wiki/Patch.CheckForUpdates) | boolean | Compares a local "version" file with a remote "version" file to see if updates are available.
