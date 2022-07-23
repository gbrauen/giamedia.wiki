# Problem
If you are running a Linux virtual machine (VM) using VirtualBox on a MacOS host, you may find that you cannot change file permissions inside the VM. This has come up in workshops when trying to change file permissions for the `giamedia/private` and `giamedia/web/sites/default/files` folders that might be used for file uploads in your Drupal system. However, this is a general problem with the use of shared folders on a MacOS VirtualBox host and so could arise with any files in `giamedia` or its subfolders because that entire folder structure is shared in the VirtualBox configurations we are using.

In this discussion, the problem appears when trying to adjust file permissions *in the VM*. Commands issued from the MacOS finder or the MacOS terminal can update, create or delete shared files and folders. The problem experienced is that when using commands in the shell of the VM that should change the permissions (`chmod`) or the ownership (`chown`) of files and folders *they may appear to work* (no errors are reported) but *they don't do anything* (file permissions and ownership just don't change).

In the remainder of this note, examples will focus on adjusting the permissions of the `giamedia/web/sites/default/files`. Compared to fixing the permissions for `giamedia/private`, this has the added complexity that the permissions of all folders in the path must be readable and executable for the contained `files` folder to be appropriately configured as a writable folder.

# Explanation
Mac OS implements an extended set of flags on files but only some of these appear in the "ls" listings we were using the other day. One of these flags "uchg" (standing for some variation of "unchanging") means the file's permissions are immutable and won't be changed by user commands. There is a command to unset the uchg flag which would then allow the files permissions to be changed.

Some discussion [here](https://stackoverflow.com/a/17255520]). See the answer linked directly that suggests using the Mac Finder to change permissions. A comment below that answer suggests use of a terminal command to make the file "not be unchangeable" (love the double negative!). This may be more useful.

```
chflags nouchg <file>
```

More information on the chflags command can be found [here](https://ss64.com/osx/chflags.html).

IF THIS WORKED, the complete answer to make the private folder writable for Drupal would be:

cd giamedia
chflags nouchg private
sudo chown -R vagant:www-data private
sudo chmod -R u=rwx,g=rwx,o= private

At this point, "ls -l" should show updated folder ownership and permissions "rwxrwx---". Drupal's status report should no longer complain about the folder being unwritable.
