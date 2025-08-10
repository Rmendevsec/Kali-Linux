## Linux shortcuts

- To open the terminal

	- **ctrl + alt + t**

- To close our terminal

	- **ctrl + shift + w**

- To maximize our font 

	- **ctrl + shift + +**

- To minimize our font 

	- **ctrl + shift + -**

- To clear our terminal

	- **ctrl + l**

```terminal
clear
```

- To stop running process in our terminal

	- **ctrl + c**

- To pause and suspend the process in memory

	- **ctrl + z**

- To auto complete 

	- **tab**

## File management & Manipulation

- To check where i'm working (current directory)

```terminal
pwd
```

	- pwd: Print Working Directory

- To know the size of files 

```terminal
ls -lh
```

	- which stands for human readable format

- To know about one command
```terminal
whatis nano
```


## File & Directory Permissions

- To change the files or folders permission we use chmod

```terminal
chmod gou=rwx test.sh
```

                   or we can also use
                   
```terminal
hmod g+x test.sh  
```

where :
	- **g**: group
	- **o**: other
	- **u**: user
- To remove the permission

```terminal
chmod go-wx test.sh
```

	- This command removes the permission of group and other wx(write and execute)

## Octal mode of setting permissions

- It is another way of giving permission in number
	- r(read) = 4
	- w(write) = 2
	- x(execute) = 1
```terminal
chmod 744 test.sh
```

- To give a permission to a files those puts in the folder

```terminal
chmod -R 777 Test
```

 
## File & Directory  Ownership

- In this case we use **chown** command It used to 
	- change file owner and group
	- change ownership of a file

```terminal

chown abebe Test

```

- And also we use **chgrp** to change group ownership

```terminal
chgrp root Test 
```

## grep & piping

- **grep** used to print lines matching a pattern
	- It is a tool that allows you to find strings or patterns in files, that means we can search or specify for the data or the strings
	- It is case sensitive
### Note:- To know more about any command we use "man" which means manual pages for the particular tool

```terminal
man grep
```

- **pipe**


## Finding Files with Locate

- **locate** used to find files by name
```terminal
locate passwd
or 
locate --all "passwd"


locate --all "passwd" | grep "/etc/"
 
```


- To know how many results we have we use **-c** ; which means count

```terminal
locate --all -c "passwd"  
```

- To ignore case sensitivity we use **-i**

```terminal
locate -i Test

```

## Enumerating Distribution & Kernel Information

 - To know the host name of our terminal

```terminal
hostneme
```

- To change our host name

```terminal
sudo vim /etc/hostname
```

- TO know the user id
```terminal
id
```
 
- To know more about our OS

```terminal
sb_release -a
```

---------------------------- or ---------------------------------------------

```terminal
cat /etc/os-release
```


------------------------------------- or ---------------------------------------

```terminal
cat /etc/*os-release
```

- To know more about our cpu

```terminal
lscpu
```

- We use uname for 
		- print system information
		- get name and information about current kernel

```terminal
uname
```

- To know the version
```terminal
uname -r
```

## Find + OverTheWire Bandit Challenge

- **find**: used to search for files in a directory hierarchy

```terminal
sudo find / -type d -name "kali"
```
        - d :- means directory
        - f :- means file

- If we want to quite case sensitivity

```terminal
 sudo find / -type d  -iname "KaLi"   
 ```

```terminal
sudo find /etc -type f -name "*.conf"
```

## Shells & Bash configuration

- To see all the shells we have

```terminal
cat /etc/shells
```

- TO switch into other shells we can simply type the shells name

```terminal
bash
```

```terminal
sh
```

```terminal
zsh
```


- To change the login shell we use **chsh**

```terminal
chsh
```

## Disk Usage

- To estimate file space usage we use **du**

```terminal
du
```

*but if we need to do human readable file*

```terminal
du -sh *
```
		- in this case s means sumerize and h means human readable
- To report file system disk space usage we use **df**
```terminal
df -h  

$ df -h | grep sd

```

## File Compression and Archiving with tar

- **tar** is an archiving utility

```terminal
tar -cf file.tar File/  
```

- To extract the file

```terminal
tar -xvf file.tar
```

- **gzip** used to compress or expand files

- To compress 

```terminal
tar -czf file.tar.gz File
```

- To extract

```terminal
tar -xzf file.tar.gz File
```



## Users and Groups & Permissions with Visudo 

- To add users into our machine we use useradd

```terminal
useradd kali
```

- To delete the user

```terminal
userdel -rf kali
```

- To change the root user password we can simply type passwd
```terminal
passwd
```

- TO switch in to other user we use su username

```terminal
su kali
```








































