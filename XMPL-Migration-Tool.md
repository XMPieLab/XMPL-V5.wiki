To convert XMPL pages to the new NG version, use the [migration tool](https://github.com/XMPieLab/XMPL-NG/tree/main/Migration%20tool).

## Prerequisite
As a prerequisite, you should install NodeJS. If you don't have a node, go to [https://nodejs.org/](https://nodejs.org/) to download and install it.

## Changes
1. The migration tool adds changes to text ADORs. Add a new directive as xmp-text.

    Before migration:
    `<p>{{xmp.r['FirstName']}}</p>`

    After migration:
    `<p><span xmp-text="{{xmp.r['FirstName']}}"></span></p>`

2. Change the XMPL library to the new version.
3. Add comments as to which attribute is not yet supported.

## Usage
To convert XMPL pages to the new version:
1. Move to the folder where the migration.js file is located.
2. Install dependencies from the **package.json** file.
3. Choose a file or folder that you want to convert, and copy its path.
4. On the command line, type `node migration.js [[Path to file or folder that you what to update to the new version]]`.
5. When the migration is complete, an `xmpNG` folder will be created in the sibling directory. In this folder, you can find copies of files with the new syntax.
6. In the folder a log.txt file will be created with information about all files that were converted. Example of the log file:
````html
D:\{{path to the file}}\page.html
<!-- ==========================================================
xmp-repeat
xmp-text-asset
not yet supported in version 4.0
* ==========================================================  -->
````
This file stores information about attributes that are not yet supported.
7. Inside the HTML files you can find comments that describe what attributes are not supported.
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
**Note.** Check what script and order script you include to head. You can find more information [here](https://github.com/XMPieLab/XMPL-NG/wiki/Cheat-Sheet-for-Web#head).

**Note.** The migration tool does not delete unneeded code.

### Single file
In the command line insert `node migration.js [[Path\to\the\file]]`.

### Folder
In the command line insert `node migration.js [[Path\to\the\folder]]`.