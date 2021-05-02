To convert xmpl pages to the new version you can use the migration tool following [the link](https://github.com/XMPieLab/XMPL-NG/tree/main/Migration%20tool).

## Prerequisite
As a prerequisite, you should install NodeJS. If you don't have a node, go to [https://nodejs.org/](https://nodejs.org/), download the installer, and install it.

## Changes
1. Migration tool adds changes to text ADORs. Add new directive as xmp-text.

Before migration:
`<p>{{xmp.r['FirstName']}}</p>`

After migration:
`<p><span xmp-text="{{xmp.r['FirstName']}}"></span></p>`

2. Change version xmpl library to new.
3. Add comments which attribute not yet supported.

## Usage
To convert xmpl pages to the new version:
1. Move to the folder where located migration.js file;
2. Install dependencies from **package.json** file;
3. Choose a file or folder that you what to convert, copy path;
4. On the command line, type `node migration.js [[Path to file or folder that you what to update to new version]]`;
5. When the migration is complete, an `xmpNG` folder will be created in the sibling directory. In this folder, you can find copies of files with the new syntax.
6. In the folder will be created file log.txt with information about all files that was converted. Example of the log file:
````html
D:\{{path to the file}}\page.html
<!-- ==========================================================
xmp-repeat
xmp-text-asset
not yet supported in version 4.0
* ==========================================================  -->
````
This file stores information about attributes that are not yet supported.
7. Inside HTML files you can find comments that describe what attributes are not supported.
````html
<tbody>
<!--xmp-repeat not yet supported in version 4.0-->
  <tr xmp-repeat="item in xmp.r['Table']">
	<td>{{item['FirstName']}}</td>
	<td>{{item['LastName']}}</td>
	<td>{{item['Gender']}}</td>
  </tr>
</tbody>
````
**Note.** You need to check what script and order script you include to head. More information you can find [here](https://github.com/XMPieLab/XMPL-NG/wiki/Cheat-Sheet-for-Web#head).

**Note.** Migration tool does not delete unneeded code.

### Single file
Insert inside command line `node migration.js [[Path\to\the\file]]`

### Folder
Insert inside command line `node migration.js [[Path\to\the\folder]]`