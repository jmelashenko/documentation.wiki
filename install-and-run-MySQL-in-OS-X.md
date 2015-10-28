since you are on the command line - it is normal UNIX behavior. You need to update the PATH variable, or type a relative path to the command.

It looks like it is in the directory, so just try:

$ ./mysqld -u root

If it complains about needing a password use:

$ ./mysqld -u root -p

Note: you can also use -uroot AND, to enter the mysql root (not UNIX/linux/MacOS root) password you could use:

$ ./mysqld -uroot -pPASSWORD

Hope this solves it for you.

[SOURCE](http://forums.mysql.com/read.php?11,360223,360332#msg-360332)