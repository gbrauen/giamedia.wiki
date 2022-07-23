# Problem
If you are running a Linux virtual machine (VM) using VirtualBox on a MacOS host, you may find that you cannot change file permissions inside the VM. This has come up in workshops when trying to change file permissions for the `giamedia/private` and `giamedia/web/sites/default/files` folders that might be used for file uploads in your Drupal system. However, this is a general problem with the use of shared folders on a MacOS VirtualBox host and so could arise with any files in `giamedia` or its subfolders because that entire folder structure is shared in the VirtualBox configurations we are using.

In this discussion, the problem appears when trying to adjust file permissions _in the VM_. Commands issued from the MacOS finder or the MacOS terminal can update, create or delete shared files and folders. The problem experienced is that when using commands in the shell of the VM that should change the permissions (`chmod`) or the ownership (`chown`) of files and folders _they may appear to work_ (no errors are reported) but _they don't do anything_ (file permissions and ownership just don't change).

In the remainder of this note, I will focus on adjusting the permissions of `giamedia/private`. Compared to fixing the permissions for `giamedia/web/sites/default/files`, this avoids the extra complexity that the permissions of all folders in the path must be readable and executable for the contained `files` folder to be appropriately configured as a writable folder.

__Notes__: 
- The ```private``` and ```sites/default/files``` folders are special in that Drupal needs to be able to write to these folders to store user uploads to the website. Most other files should not be writable by the ```www-data``` account. All other files under ```giamedia/web``` must be readable (```r--```) by the ```www-data`` account running the web server and all folders under ```giamedia/web``` must be readable and executable (```r-x```) by ```www-data```.
- Because the solution discussed here affects the permissions flags but does not allow file/folder ownership to be changed, we will solve this by loosening the permissions on folders within the VM. This solution would be __unacceptable on a production web server__ because it could compromise the security of your system. Such a production system is unlikely to be a MacOS-hosted VM, in my experience. For a development system, in which the VM is isolated from the Internet, this solution should be fine.
- For a general discussion of file and folder permissions for a Drupal installation on a Linux system like the VM we are using for training purposes, see [here](https://www.drupal.org/docs/security-in-drupal/securing-file-permissions-and-ownership).

# Explanation
Mac OS implements an extended set of flags on files but only some of these appear in the WM `ls` listings. One of these flags "locks" file permissions, preventing user accounts from changing the permissions and ultimately preventing those files from being deleted or modified (accidentally?).

## Linux file permissions

When you display file or folder information in the Linux shell using the `ls` command, you are shown information about ownership, permissions to read or modify or use, file size, and modification date for each file listed. Example:

```
vagrant@drupalvm:/var/www/drupalvm/giamedia$ ls -l private
drwxrwxrwx 1 vagrant vagrant      0 Jul 31  2021 private
vagrant@drupalvm:/var/www/drupalvm/giamedia$
```

The private folder is listed and the first few pieces of information on that line mean:

- drwxrwxrwx
  - d: this is a folder;
  - rwx: somebody has read, write and execute permissions; there are 3 groups of permissions (3 groups of 3 letters) in order: file owner permissions, group permissions, and "other" (a.k.a. public) permissions. If any letters are replaced by "-", that group does not have the associated permission.
- vagrant (1st occurence): file owner - the vagrant account owns this file.
- vagrant (2nd occurence): group ownership - any account in the vagrant GROUP will have the associated permissions (2nd group) if account ownership does not override.

The Drupal software runs under the web server processes and in our VM run using the `www-data account`. Typically, the way to make this work is that the private file is owned by your working account (`vagrant`) and the `www-data` account gets access to do things for the Drupal software via group ownership. You would then want the line for private to look something like:

```
drwxrwx--- 1 vagrant www-data      0 Jul 31  2021 private                   (1)
```

This would mean that you running commands using the vagrant account have `rwx` access and can read the folder, write to the folder and enter (execute) the folder (the first `rwx`). Similarly, the web server running the Drupal software under the `www-data` account would have the same permissions (second `rwx` grouping). Meanwhile, other users, ignoring system administrators, would have no access to the folder because they are denied all permissions (`---` constituting the flags for "other users"). More information [here](https://linuxhandbook.com/linux-file-permissions/).

But if you are having trouble with file permissions in a MacOS-hosted shared folder, we will fix the problem with permissions but not ownership. So instead of the above, we will open up permissions to allow all users, including the `www-data` account that runs the web server, to access the folder (and it's subfolders) using public permissions. This means we will set the folder to have these permissions:

```
drwxrwxrwx 1 vagrant vagrant      0 Jul 31  2021 private
```

This looks like what we started with. But remember, we have to deal with the invisible (to the VM shell) flags that the MacOS host imposes on the VM. We'll do that first.

## Adjusting Linux file permissions and ownership

To adjust file permissions and ownership in Linux, you use the `chmod` and `chown` commands, respectively. On a production server and systems not subject to the MacOS host problem described here, you would set the file ownership and permissions using:

```
sudo chown -R vagrant:www-data private
chmod -R u=rwx,g=rwx,o= private
```
The first command changes the ownership of the ```private``` folder and, because of the ```-R``` flag ("recursive"), any files and subdirectories inside ```private``` so that the owner is the ```vagrant``` account and the files and folders are assigned to the ```www-data``` group. This command must be preceded by ```sudo`` (or be run by the system administrator) because changing ownership of system resources is always a privileged action.

The second command recursively changes the permissions of the folder ```private```, and any subdirectories and folders it contains, to allow read, write and execute for the ```vagrant``` account and any account included in the ```www-data``` group while blocking all access by other accounts. For more information on these commands, see [here](https://linuxhandbook.com/linux-file-permissions/), [here](https://www.howtogeek.com/437958/how-to-use-the-chmod-command-on-linux/) and [here](https://www.howtogeek.com/438435/how-to-use-the-chown-command-on-linux/). The second command above assumes that you are running it while using the ```vagrant``` account and the first command ensures that account owns the file. If this is not the case, you likely need to add ```sudo``` to the front of the second command as well.

Now, if the above commands __did not change the file permissions and ownership__, then you need to make the MacOS host allow the files to be changed.

## Turning off MacOS ```uchg``` flags

Although the previous commands to examine the file ownership and permissions were run from the Linux shell, we now need to run commands in the MacOS shell itself. Open a terminal window and change directories to get into the shared ```giamedia``` folder. Even in the MacOS shell, the ```ls``` command will only show some of the flags on a file. In general, the display will look exactly the same or very similar to the file displays shown above for the Linux shell. However, if you were unable to change permissions and ownership, it is __very likely that the ```uchg``` flag has been set__ on the files with which you are working. 

The ```uchg``` (standing for some variation of "unchanging") flag means the file's permissions are immutable and won't be changed by user commands. There is a command to unset the ```uchg``` flag which would then allow the file permissions to be changed. See discussion [here](https://stackoverflow.com/a/17255520), suggesting the use of the Mac Finder to change permissions (although this did not work for me and would be clunky, if it did), but also a comment below that answer suggesting use of a terminal command to make the file "not be unchangeable" (love the double negative!). The terminal command seems more useful.

In the terminal, from within the ```giamedia``` folder, run the command

```
chflags -R nouchg private
```

More information on the chflags command can be found [here](https://ss64.com/osx/chflags.html).

Once you have turned off the ```uchg``` flag (```nouchg```) for the private folder and its contents, you can change the folder and file permissions as needed in the Linux shell. Try following the instructions in [the section above](https://github.com/gbrauen/giamedia/wiki/MacOS-host%3A-file-permissions-for-shared-folder-and-files/_edit#adjusting-linux-file-permissions-and-ownership). If the ```chown``` command does not work then you will need to make the files and folder accessible for "other" users to let the web server write files and folders in ```private```.

The ```chown``` command will not be affected by unsetting the ```uchg``` flag so you will probably have to open up file permissions to all users:

```
chmod -R u=rwx,g=rwx,o=rwx private
```
or equivently (and much shorter - see the [```chmod``` documentation](https://www.howtogeek.com/437958/how-to-use-the-chmod-command-on-linux/)):
```
chmod -R 777 private
```
Again, this would be __insecure on a system visible on the Internet__ and should only be done on a protected system like the VM in our development environments.