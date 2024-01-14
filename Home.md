# Wiki of *pwnedk*

# Roadmap of pwnedk

New features the author want's to implement. If you want to see other features here let's start a discussion.

## 1 Direct file input

Parameter *-fd <FilePath>*

Background:

At the moment, to use a file as input you have to pipe a file into pwnedk to check a list of passwords.

E.g.:

`cat file.csv | pwnedk -p 1 3

If you forget to delete the file, all your passwords are lying around in clear text. To make this more secure it may be reasonable to introduce an additional command line parameter to read directly from file and delete it automatically afterwards. A confirmation in the beginning to delete the file should avoid unintended deletions.

## 2 Quiet (no confirmation for deletion in direct file input)

In conjunction with **Direct file input** the switch *-q* will cause not ask for confirmation to delete the file.

## 3 SHA-1 hash code instead of passwords

Parameter *-h*

If you have your password(s) as SHA-1 hash code pwnedk just performs with SHA-1 hash code as input.

