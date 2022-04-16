# Change management
Change management is the process we use to create, deploy and manage changes on a Violet Rails system. 
## CMS
In the CMS, each page can be part of 3 releases. The current release (named after the `public path`), the staged release (next version, named after the `public path` + `name` + `-staging`) and a backup of the current release (named after the `public path`-release-date-etc`)
### Example
Here we see for the page `/` (that is named root) the current release is named root and is mapped to `/`. A new page `root-staging` has been created that maps to `/root-staging`. Right before cutting over, we will copy the contents of the root page (in raw HTML format, not with WSIWYG encoding) and create a new page named 'root-pre-etc' that will map to `/root-pre-etc`.
<img width="1728" alt="Screen Shot 2022-04-15 at 7 39 31 PM" src="https://user-images.githubusercontent.com/35935196/163687426-79c3f37d-bb0f-4368-8725-03311ac55ca9.png">
