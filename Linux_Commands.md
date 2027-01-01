Linux:
======

It is an open-source operating system based on the Linux kernel. It is widely used in servers, cloud computing and DevOps environments. It is case sensitive. 

Linux provides a command-line interface (CLI) to interact with the operating system using commands

We connect to the server with SSH clients like git bash, putty etc.

$ -> normal user

sudo su -> root access. It can install any software. 

# -> super user

sudo su - -> /root -> root user home directory

pwd -> present working directory

/home/ec2-user -> home directory

cd -> change directory or to home directory from anywhere

ls -> list subdirectories

ls -l -> long format alphabetical order

ls -lr -> reverse alphabetical order

ls -lt -> latest files on top

ls -ltr -> latest files at bottom

clear -> clear the screen

uname -> print os/kernel information

man uname -> print detailed information

hidden files/folders starts with .

ls -lart -> hidden files and folders

touch <file-name> -> create the file

mkdir <folder-name> -> create a folder mkdir means make directory

cat > <file-nme> -> enter the text you ant

press enter and ctrl+D

cat <file-name> -> read the text what you enter

cat >> <file-name> -> >> means append it means cant override the previous content

> -> redirection, usually overrides the previous text

>> -> appends the previous text

rm <file-name> -> remove the file

cd <folder-name> -> we can go to the folder

cd .. -> one step back

rmdir <folder-name> -> remove the folder

cp <source> <destination> -> It is used to copy files and directories from one location to another

ex:- cp <file-name> <folder-name> -> copy the file and paste into folder

mv <source> <destination> -> moving the file  and it is used the rename the files and directories

ex:-mv <file> <folder> -> move the file to folder

wget <file/url> -> It is used to downloading the packages

curl <file/url> -> It is used to see the content in the screen it will not download by default and it s used to hit the API urls

grep -> command to search inside the file

grep <word to search> <file> -> display the matching lines

-i -> case insensitive
-v -> non matching lines
-n -> display line numbers
-c  -> matching line numbers count
$-> ending character
^ -> starting character
grep "word to search$' file-name -> display ending word
grep '^ word to search' file-name -> display starting word
ctrl + r start typing you  can see the commands you used

head < file-name>-> display top 10 lines default
tail <file-name>-> display  bottom 10 lines by default
head -n <number><file-name> -> if you want to specific number to display at top
tail -n <number><file-name> -> if you want to specific number to display at bottom
head -n <number> <file-name> | tail -n <number> -> display specific lines
    <output>                      <input>

Piping is used to pass the output of one command as input to another command using the pipe (|) operator.

tail -f <file-name> -> to see running logs -f means follow the log

echo -> print thee what you given

echo <text> | cut -d "" f -> cut the text

cut is extracts selected data
-d "" is separator
-f is field number

/etc/passwd -> to see users information
cut -d "" -f /etc/passwd -> display Linux user names
awk -F "" '{print $NF}'
aw -F ":" '$3>1000{print $1,$3}' -> print the user information which are not system user


VIM EDITOR -> Visually Improved
============

vim <file-name> -> file is present it will open the file

if file is not resent we create and open the file

vim <file-name> -> we are on esc mode

press i -> we can enter the text

then press esc after that we press : we go to command mode/colon mode

colon mode
===========

:q -> quit
:wq -> save the file
:q! -> dont save any changes, force quit
:set nu -> display numbers
:<line-number> -> cursor goes to particular line number
:/<word to search> -> top to bottom
:?<word to search> -> bottom to top
:<line-number>d -> delete that line
:%d -> delete everything
:noh -> dont highlight
:<line-number>s/<word to find>/<replace-word> -> replaces first occurrence
:<line-number>s/<word to find>/<replace-word>/g -> replaces all occurrences
:%s/<word to find>/<replace word>/g -> all occurences in all lines

Esc mode
=========

gg -> takes top of the file
shift + g -> takes bottom of the file
u -> undo
ctrl + r -> redo
dd -> deletes the line
yy -> copy the line
p -> paste below that line
shift + p -> paste above that line



User Management
================

in user management we have user, group, roles, permissions
user -> human
group -> group of humans, team
roles -> position
permissions -> access level to that roles

useradd <user-name> -> create the user
id <user-name> -> to see user information
cat /etc/passwd -> all users information
cat /etc/group -> display all group information

A user in Linux will have only one primary group and atleast one secondary group

hen you create user, group also will be created with same name

groupadd <group-name> -> create the group
usermod -g <group-name> <user-name> -> user assign the group -g means primary group
usermod -aG <group-name> <user-name> -> user assign secondary group also -a means append

passwd <user-name> -> set the password
by default only key-based authentication are enabled

/etc/ssh/sshd_config -> ssh configurations are here
sshd -t -> check the syntax of config

how to give sudo access to the user
/etc/sudoers

gpasswd -d <user-name> <group-name> -> user remove that particular group

usermod  -L <user-name> -> lock the user

tar -cf <file-name>.tar.gz <folder>
tar -xf<file-name>.tar.gz


userdel -r <user-name> -> delete the user

Permissions
=============

either owner of the file or root user can only change access levels

-rw-           -r--          -r--
User/owner    Group          others

notations:- u   g    o

- denotes file
R - read - 4
W - write - 2
X - execute - 1

chmod o+w <file-name> -> chmod means change modification o+w means give write access to the others for that file 

ownership
==========

chown <user> : <group>

ownership can only be changed by root user. not even owner of the file can change the ownership

Package management
====================

dnf install <package-name> -> install the package
ex:- dnf install  nginx
dnf remove <package-name> -y -> remove the package without interrupting
dnf list installed -> displayed what software is installed and that versions
dnf list available -> what softwares are available

Service management
==================

systemctl start <service-name>
systemctl restart <service-name>
systemctl stop <service-name>
systemctl status <service-name>
systemctl enable <service-name>
systemctl disable <service-name>

systemctl status <service-name> -> to check the services is running or not

Network management
====================

https -> 443
http -> 80
ssh -> 22
sql -> 3306

netstat -lntp -> network statics
l -> listening
n -> port number
t -> transfer protocol
p -> programs

Process management
===================

 ps -> process started by current user
ps -ef -> display server start process
whatever task you give to Linux. first will create on PID then we work on it, give the results and complete the process

two types of process:
1. background process
2. foreground process -> block the screen we can't do anything

sleep 10 -> it is a forground process it dont work 10 seconds
we want  command move to background process we used sleep 10 &

kill PID -> which process to delete

top -> displays which process is  consuming memory, cpu etc

if anything is blocked get all the logs like server logs, app logs, DB logs, heap dump etc

kill the process then restart services




































