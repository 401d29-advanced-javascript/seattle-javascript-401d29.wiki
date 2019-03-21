Node.js File System (FS) is designed to allow the integration of computer files into program applications.
FS can be installed with NPM
~$ npm install fs
which will be added as a dependency in the created package.json file after npm has been initialized
the use of require() method is required in order to use fs
--
const fs = require('fs');
--
fs can be used to: 
read files   --  fs.readFile()
create files --  fs.appendFile()  appends specific content to the file, if the file does not exist, it is created     
             --  fs.open()        will open a specified "flagged" file
             --  fs.writeFile()   replaces a specific file and content if exists, otherwise both are created
Update files --  fs.appendFile()
             --  fs.writeFile()
Delete files --  fs.unlink()      will delete a specific file
Rename files --  fs.rename()      will rename a specific file
                 