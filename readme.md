### 
![alt text](image.png)
###
![alt text](image-1.png)
-L lock user
###
![alt text](image-2.png)
you are using ssh with username and password of user
###
date command
passwd command to change passwd htktb old w new
###
linux deal with everything as a file 
to check file type use command file
![alt text](image-3.png)
###
cat file1 file2   //he3ml print two files
less // be3ml print page by page

head file1  // display first 10 lines
tail file2 // display last 10 lines

head -n 1 file  // display first line
tail -n 1 file // display last line
###
history command to show commands run
!11 he3mlk run llcommand 11
!! he3ml run l25r command

![alt text](image-4.png) backslash to run on multiple line
ctrl+A jump to beginning of command line 
ctrl+E jump to end of command line

###
linux file system
from image some directories have shortcuts
![alt text](image-5.png)
ls / to list
ls -l / to list with info
tree -L 1 / // to list first level of directories

### type directories in linux
![alt text](image-6.png)
/usr/bin --> regular user commands
/usr/sbin --> root user commands
/use/local/bin --> some customized progs install there like aws
![alt text](image-7.png)
which + command  // 34an t3r command dah tb3 bin sbin local


/boot bootable files to boot
/dev device files zai mouse keyboard harddisk // linux act with them as files

/etc 34an lw 3aiz ta5od backup llsystem bta3k dah feh kull configs llsystem
/home -> 2ay user gded bt3ml home t7teh
/home/ali    
/home/megs 
root user home bta3o -> /root
/run Runtime data for processes started since last boot .. bbtms7 ma3 kul boot
/tmp temporary files files more than 10 days not opened or modified deleted
/var/tmp hna files bto3d 30 days
/var 2ay files change with time ex: logs , database logs , webserver zai apache


### types files in linux
![alt text](image-8.png)
- Regulalr file zai txt,png
d Directory 
L Link
C Special File zai memory mouse keyboard
b Blocked Device hwa hardware , memory , iso
![alt text](image-9.png)  // ls -l

cd ~ cd // 2 both 2ro7 home cd ~karim 2roh home bta3 karim
cd .. // one layer up
cd - // back to last path

### ls
ls -l  // with more info
ls -a // hidden files
ls -la 
ll 
ls -lt // to list with time sorted nearset to oldest
ls -ltr // hna zai 2le fo2 bs reverse order bs nta htsd5dm dah 2ktr btb2a 3aiz newest yb2a t7t 34an t4ofo bzat fe logs
cd /var/log
ls -lR   R m3naha recusrive ygeb kul haga w 2le gwaha
ls -l ~karim // list file home karim

dir command near to ls

### 
mkdir 
cp file newfile // copy file
cp -r directory new-directory
mv file new-file // lw nfs directory he3ml rename
rm file // remove file 
rm -r directory  // remove directory feh files
rmdir directory // remove directory
rm -f file1   // force remove 2ms3 file mn8er mts2lne
rm -rf dir1   // force remove dir mn8er mts2lne
rm -rf * // 2ms7 kul hagaa
###
touch to create file
touch {fiel1,file2,file3,file4}
mkdir dir1 dir2 dir3
touch file1 file2 file3
mkdir dir1/dir2/dir3  // hedek error lw dir1 2aw dir2 me4 mowgod
mkdir -p dir1/dir2/dir3  // kda me4 he7sl error
cp -r /etc/* .  /// he3ml copy llcontents 2le gwa(me4 etc dir nfso 2le gwah) hna 3nde
cp file2 file2 file3 /root // h3ml copy l3 files


### Hardlink and Softlink
![alt text](image-10.png)
Hardlink and Originalfile have same inode

### Inode table
used to save metadata of file in linux
hardlink w file 3adi lehom nfs inode , softlink mlo4
softlink not a directreference
inode contain metadata about file
![alt text](image-11.png)

### ln command
ln passwd hard-link-passwd
ln -s passwd soft-link-passwd

ls -li  // 34an ygeb inode number
hard link w file 2sle lehom nfs inode number
shortlink mlho4
![alt text](image-12.png)

hardlink menf34 yt3ml ldirectory 
hardlink menf34 yt3ml fe filesystem  mo5tlf 3n mkan file 2sle lfile  // leh 34an kull file system beb2a leh inode mo5tlf /dev 8er /var
![alt text](image-13.png)

### pattern matching
* any character zero or more
? any one character
[ab] a or b 
[!ab] not a or b
[a-g] a to g
[^a-g] not (a to g)
ls file* 
ls [f-F]ile

### grep command
![alt text](image-14.png)
grep -l bash /etc/passwd   // show file contain bash
grep -e karim -e root /etc/passwd

### Regular Expression
![alt text](image-15.png)

### cut and tr
cut -d : -f 1 /etc/passwd
cut -d , -f 1,7
cut -c 1-5 /etc/passwd he3ml list l2wl 5 7rof
cut -c 1- /etc/passwd he3ml list mn 2awl 7rf ll25r

echo "hello" | tr a-z A-Z
echo "hello man" | tr [:space:] '\t'

###
![alt text](image-16.png)
section1 user commands
section8 privilliged commands
1,5,8 most important sections
to search inside man
man -K "print files"
![alt text](image-17.png)

### --help to check command options easier than man

useradd --help
### input output redirection
![alt text](image-18.png)
ls -l > ./text
ls -l >> ./text // append
> to redirect std out
2> to redirect std error
2>> to append error

std input 
cat < input.txt

find / -name passwd // to search for file 
// find / -name passwd > output.txt 2> error.txt
// to ignore error /dev/null
find -name passwd 2> /dev/null
// to redirect both to same file
&> file.txt // hekon feh stdout and stderror

### pipe
 ls -l | grep file
 ls -l | wc
 ls -l 2>/dev/null | wc // 3dd lines 2le me4 error
ls -t | head -n 5 > output.txt

### vim escaped

### shell variables
two types of variables 
shell and user defined
x=10 // user defined
echo $x
shell variables
set | less // to show all shell variables

bash to open new bash shell
su - to switch to root
lw 8ert fe shell variable mn shell dah me4 permanent 
pwd read from shel variable $PWD

![alt text](image-19.png)

to export variable to other shell
x=10
export x
bash
echo $x  // 10

### PATH  variable
![alt text](image-20.png) // 34an kda bn7ot /usr/local/bin
mmkn 270t haga fe 2ay mkan w 7oto hna zai 3ml script Date fi /home/karim
![alt text](image-21.png)
PATH+$PATH:/home/usr  // to append

### to change shell variable permanent
~/.bashrc kull lma tft bash gdeda bet3ml run
~/.bash_profile kull mra bt3ml login 3la system bta3k y3ml 
~/.bash_logout be3ml run w nta bt3ml logout ll bash

lw 3aiz 7aga perminant n7otha fe ~/.bashrc

// defaults bto3 bashrc w profile mnhom kul user gded be5od ~/.bashrc 
/etc/bashrc
/etc/profile

### unset to empty variable
x=10
unset x
echo $x  // fadii

### export - sourcing
![alt text](image-22.png)
![alt text](image-23.png)

### linux multiusers
need account to each user user
UID : userid
superuser: root use uid = 0
regular user : daily jobs  1000 to 60000
system users: more power than regular user 201 - 999

1-200 system account users (used by sytem cant be used as login)
(they use nologin shell)

### id command
 to show users ids info  /// any one can show all users id

### /etc/passwd
kull line feh user
beb2a feh system users range 1-200
7 fields
1- username
2- password bs 2t4al w b2a fi /etc/shadow
3- UID
4- GID
5- Real name for user
6- home directory for user
7- default shell program for user 

### Group
to add users to Group and permissions to group to all users in group
primary group secondary group

primary group bekon b2sm user w nfs userid btt3mlha create ma3 create user
2ay user 2adr 2d5lo 2ktr mn 1 secondary group
lma user be3ml file bea5od primary group
/etc/group
fields
1- group name
2- x
3- group id
4- list of users who are members of a group
id command to show userid and groupid

### gain super user access
su - // switch to root by default
su - kariem // switch to user you will be asked for password if you are not root
 - // bt5le tro7 home bta3 user lgded

 other option use sudo if you take sudo permissions to use (sudoers)

 sudo usermod -L user01 // to lock other user

 /var/log/secure  // dah file beb2a feh logs lw 7d 2st5dm sudo w hwa m3ndo4 permission

 ### how to grant Superuser access (sudoers)
 add to /etc/sudoers
 use visudo // to open file directly 
 username ALL=(ALL)ALL  // add this line to add user to sudoers
 %grpname ALL=(ALL)ALL  // add this line to add grp to sudoers 
 wheel grp is in this file so anyone inside it have sudo priviliges

 ### to add new user
 useradd username
 lw 3aiz t3ml customize ll7aga bnst5dm useradd --help w t4of
 b3d lma bt3ml user m7tag tdelo password 34an n3rf nst5dmo
 passwd username
 ### userdel
 to remove user must have sudo priviliges
userdel -r   // to remove user with home directory
 
 ### to modify user use usermod
 usermod -- help to know all options
 usermod -g // to change primary group
 usermod -G wheel user1 // add wheel as secondary grp and remove other
 usermod -aG wheel user1 // append 
 usermod -L user1 // to lock user1
 usermod -U user1 // to unlock user1

### groupadd , groupdel , groupmod
groupadd -g 3000 group1
usermod -aG group1 user1

### user password parameters (/etc/shadow)
beb2a feh encrypted password root only can access
each user here has line in /etc/shadow
![alt text](image-24.png)
we deal with this file using chage command
use chage --help to know parameters
![alt text](image-25.png)
chage -m 2 -M 90 -W 7 -I 7 kariem
m: minimum days to change password
M: Max days to not change password
W: warning days to change password
I: inactivity period after Max days (days before actual lock and after max days)

### nologin shell
used by system accouts
![alt text](image-26.png)
usermod -s /sbin/nologin sshd

### permissions
![alt text](image-27.png)
![alt text](image-28.png)

### chmod to change permissions
![alt text](image-29.png)
lw 3ndk file lek 3leh write permission bs mfe4 read tktb ezay
echo "ss" >> file1
![alt text](image-30.png)
chmod -R g+rwx dir1 // dah 3ml add llgroup rwx bs recusrive 3la dir1 y3ni files 2le gwa 
![alt text](image-31.png)
![alt text](image-32.png)

### chown chgrp
![alt text](image-33.png)

### special permissions
![alt text](image-34.png)
![alt text](image-35.png) // no permissions at all how users change their passwords using passwd command
![alt text](image-36.png)  // so this command will act on file as a root
![alt text](image-37.png)
![alt text](image-38.png) // /run/log/journal  // directory wa5od special group id m3nah 2ay file hea5od nfs group bta3 directory
![alt text](image-39.png) // slocate file wa5od special group permission 34an lma y3ml run y3ml rul 3la db bnfs group permission bta3 db group 2le hwa read bss
![alt text](image-40.png) --> group 3leh read bss

s user id -> apply only for executable files as passwd
s group id -> apply only for executable files as locate and also dictionaries
sticky bit -> apply only for dictionaries

we took owner of file have special permission not other file ![alt text](image-41.png)

sticky bit
![alt text](image-42.png) cant remove inside this directory only files i own

![alt text](image-43.png)


### umask
![alt text](image-44.png) bta3 root

file 3latol linux be4el execute mno by default

![alt text](image-45.png) bta3 normal user

to make umask permanent
![alt text](image-46.png)


### processes in linux
process is a program in execution
![alt text](image-47.png)
in bash when you run app the new app is the child

ps aux , ps lax ,ps -ef // all of them show all process but with different shape

![alt text](image-48.png)

pstree  // to list processes as a tree shape
pgrep -u kareem -l  // to list all process of karim

### processes in fg and bg
ls -lR / &>/tmp/all-files.txt &   // will run in fg
jobs  //to get all processes in bg
fg %(job id)  // to return process again to foreground
ctrl+z to stop process in fg


### signal to processess 
![alt text](image-49.png)
most needed 1,9,15  (reload process,aggressive termination , polite terminate)
kill -9 pid  // kill take process id
pkill -9 vim  // take process name

kill pid
pkill vim  // by default send signal 15
kill all sleep // y2fl kull sleep processes

pkill -U karim  // kill all karim processes

### top command
top // to show processes in real time
summary of avialable options inside top
![alt text](image-50.png)

### manage process priority
![alt text](image-51.png)
default priority of processes is 0
nice , renice commands
![alt text](image-52.png)
![alt text](image-53.png)
you can show nice of process from top

### systemd
first process with pid = 1 which load system resources and server daemons 
![alt text](image-54.png)
![alt text](image-55.png) // list all active services
// zwod --all to list active and inactive
systemctl --failed --type=service  // list failed service
systemctl status sshd.service // to get status of service 
// loaded means in memory
// active (running)
// active (exited) 5lst
// enabled // t4t8l ma3 restart
![alt text](image-56.png) // service status options

![alt text](image-57.png) // to check service is enabled is active is failed

systemctl (start - restart - reload) sshd.service  // to start or restart or reload service
// reload means reread configs of service same pid
  restart // stop and start will change pid

systemctl (enable - disable - start - stop) httpd.service
systemctl list-dependencies httpd  // to show what httpd depends on 

### mask service
to prevent service to be started
systemctl mask httpd
sytemctl unmask httpd
![alt text](image-58.png)

### system log in linux

logs are saved in text file at /var/log 

two service handles syslog message
1- systemd-journald /run/log/journal // bt3ml save llogs as binary (not permanent deleted after reboot)
2- rsyslog btktb logs fi /var/log (persist across reboot)

### system log files /var/log
![alt text](image-59.png)


### syslog priorities
![alt text](image-60.png)

### configuration file of rsyslog
![alt text](image-61.png)  // hna bt7ot kull type of log yro7 fen
any change add systemctl reload rsyslog


### logrotate (log file rotation)
![alt text](image-62.png)
/etc/logrotate.conf // dah file 2le feh configuration 3n log rotate
![alt text](image-63.png) // logger command

### journalctl
journalctl -n  // show last 10 logs
journalctl -n 5 // only show 5 logs
journalctl -f // live
journalctl -p error // show severity error
journalctl _SYSTEMD_UNIT=sshd  // show logs of defined service

### how to make journalctl permanent
steps
1- mkdir /var/log/journal
2- chown -R root:systemd-journal /var/log/journal
3- chmod g+s /var/log/journal
4- vi /etc/systemd/journald.conf  // change Storage=persistent inside the config file
5- systemctl restart systemd-journald  //reload service 

### Netwoek in linux
to show interfaces and private ip
ip add show
![alt text](image-64.png)
192.168.1.9/24  // this is my ip and 24 is subnet mask
to check connectivity first think with ping command
to check route
![alt text](image-65.png) // first ip (router ip or gateway ip) second is your machine ip

### you want to reach place but you couldnt
first check your interface // check it takes ip
then ping your router check you can reach

### tracepath command to check connectivity between hosts
tracepath google.com
8.8.8.8  // dns bta3 google

tcp: connection oriented protocol
udp: connectionless protocol

### sockets and ports
![alt text](image-66.png)
services // use special ports but clients use random ports
cat /etc/services // to show services with default ports
ss // command to check about services and ports
ss // used to check all ports which is listening and which service use this port

### network configuration 
nmcli // command used to modify network configurations files written at directory /etc/NetworkManager/system-connections/
one conection up with one interface at a time ..
![alt text](image-67.png) // one of the files inside /etc/NetworkManager/system-connections
// method=auto  // means y3ni 2no DHCP service will give us ip

### nmcli command the command used with network manager files
nmcli device status  // to show status of NIC devices
nmcli connection show  // to show connections with each device (only one connection per device)

nmcli conn add     // to add connection
nmcli conn mod     // to modify conneection
nmcli conn remove  // to remove connection

### nmcli connection add
![alt text](image-68.png) // we define connection name ,type,interface card ,ipv4/mask,gateway ip, auto connect (to connect after restart),method (manual means not take ipv4 mn dhcp)

![alt text](image-69.png) // Here I added another connection but its not connected to device
![alt text](image-70.png) // how i will activate it to take interface
nmcli connection up dynamic-ens224  // this will activate it and down other 
nmcli connection down dynamic-ens224 // this will deactivate it and up other

### to disconnect device and return it (device here means network interface card)
![alt text](image-71.png)


### to modify network config
![alt text](image-72.png)
![alt text](image-73.png)
![alt text](image-74.png)
![alt text](image-75.png)
![alt text](image-76.png)

### hostname
its the name why machine name appear in network
maybe you need to change to be more good defined or to prevent problems with machines have same hostname in same network
![alt text](image-77.png)


### DNS Resolvers in linux
first  /etc/host          // local dns bta3k // dah 2awl wa7d system be3mlo check 34an keda sa3at bt7ot 7gat zai ip docker container w t4aor 3leh b dns flma tft7 browser w tktb dns yro7 3la file dah w ygeb ip 2le fe file

second /etc/resolv.conf   // dah bnhot feh dns 2le be3ml resolve example 8.8.8.8
![alt text](image-78.png)  
// lw 3ndi dns private 5as b4arka bro7 27to fe /etc/resolv.conf

### another method to add to interface dns
![alt text](image-79.png) // lazm t3ml down and up to activate connection
lma tro7 t3m cat ll connection t7t /etc/NetworkManager/system-connections  // htl2eh 2t7t

### filesystem and mountpoint
![alt text](image-80.png)
df -h // to get overview about filesystems in os
du -h /var/log  // to get disk usage
du -hs /var/log // to get disk usage summary
lsblk // to get data about harddrives


### how to use partition
note: we are escaping part of creating a partition we are starting after its created
to start using partition you must mount it
mouniting point is a normal empty directory  // will be filled with data after mount
lsblk -fp // to get partition created and start mount it 
![alt text](image-81.png) // to mount partition  // remember data stored in partition not mount file
// to check its mounted use  df -h
umount /data  // to unmount but must not open it during umount (will tell you target is busy)

lsof command to check if a proccess access directory 
![alt text](image-82.png)


### locate & find to search for files
locate faster as it use database
find slower but have more options than locate
![alt text](image-83.png)