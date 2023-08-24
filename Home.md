Welcome to the ubuntu-jvm wiki!

## Add the vboxuser account to sudoer

<br>`vboxuser@Ubuntu-vm:~$ whoami`
<br>`vboxuser`
<br>`vboxuser@Ubuntu-vm:~$ su root`
<br>`Password: `
<br>`root@Ubuntu-vm:/home/vboxuser# adduser vboxuser sudo`
<br>`Adding user ``vboxuser' to group ``sudo' ...`
<br>`Adding user vboxuser to group sudo`
<br>`Done.`

## Install default-jdk (OpenJdk 11)
 `vboxuser@Ubuntu-vm:~$ sudo apt install default-jre`<br>
`[sudo] password for vboxuser: `<br>
`Reading package lists... Done`<br>
`Building dependency tree... Done`<br>
`Reading state information... Done`<br>
`The following additional packages will be installed:`<br>
### Jdk Version
`vboxuser@Ubuntu-vm:~$ java -version`<br>
`openjdk version "11.0.20" 2023-07-18`<br>
`OpenJDK Runtime Environment (build 11.0.20+8-post-Ubuntu-1ubuntu122.04)`<br>
`OpenJDK 64-Bit Server VM (build 11.0.20+8-post-Ubuntu-1ubuntu122.04, mixed mode, sharing)`<br>
v



