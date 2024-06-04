# Local Hosting

To host a file locally, simply paste the file into the hostingLocal folder with the domain as it's name (eg. test.com). The address will be `localpb://{domain}/` You can also put a folder in it and it will register the address as `localpb://{domain}/file.txt`

E.g. `localpb://test.com/`, `localpb://test.com/testInFolder.html`.

It functions as a normal site in the VM, i.e. you can read data normally with syscall ids 00000101 and 00000110 (More info in code section).