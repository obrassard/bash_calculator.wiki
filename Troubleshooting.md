If the command doesn't execute please follow these steps:

**A.** On v1.1.0 and above we partially based the script on bc command processor to be able to calculate decimals. Thus, **make sure that bc is installed on your system.**
On macOS computers and some Linux distro _bc_ is already installed by default, however if it is not the case on your system, you can probably install it.

Use the below command to install bc  in Ubuntu or Debian:
```shell
apt-get install bc
```
Or this one for CentOS / RHEL / Fedora:
```shell
yum install bc
```


**B.** Make sure you copied one of the file in a location recorded in your $PATH
```shell
# Remember that you can use this command to see what repository are recorder in $PATH
echo $PATH
```

**C.** Make sure that the file have executions permissions
```shell
# To make a file executable use this command
cd [path/to/the/file]
chmod 755 calcul
```

**D.** Make sure you enter the command correctly or you don't renamed the file, otherwise you must enter the new name of the file instead of _calcul_ when you use it in terminal.

**E.** If you tried all of the above and it still doesn't work please [create an issue](https://github.com/obrassard/bash_calculator/issues/new) with explications and details.