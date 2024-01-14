# Direct file input

Parameter *-fd <FilePath>*

Background:

At the moment, to use a file as input you have to pipe a file into pwnedk to check a list of passwords.

E.g.:

`cat file.csv | pwnedk -p 1 3

If you forget to delete the file, all your passwords are lying around in clear text. To make this more secure it may be reasonable to introduce an additional command line parameter to read directly from file and to overwrite and delete it automatically afterwards. A confirmation in the beginning to overwrite and delete the file automatically should be asked to avoid unintended deletions.

The overwriting should be secure, but can it be secure. Alternatively, the file could be saved in a ramdisk anyway beforhand by the user.