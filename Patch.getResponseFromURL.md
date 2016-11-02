#getResponseFromURL

> public string getResponseFromURL(string url)

##Parameters

Type | Name | Description
----| ---- | ----
string | url | Full URL. EX:"https://www.dropbox.com/s/y1lckubwva024pb/version.txt?dl=1"

##Description

Calls a url and returns the contents from it as a string.

##Example

```
using GameDevRepo;

void Start() {
    PatchSystem patch = new PatchSystem();
    string contents = patch.getResponseFromURL("https://www.dropbox.com/s/y1lckubwva024pb/version.txt?dl=1");
    Debug.Log("File Contents: "+contents);
}
```