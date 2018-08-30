Wiki:            https://wiki.termux.com
Community forum: https://termux.com/community
IRC channel:     #termux on freenode
Gitter chat:     https://gitter.im/termux/termux
Mailing list:    termux+subscribe@groups.io

Search packages:   pkg search <query>
Install a package: pkg install <package>
Upgrade packages:  pkg upgrade
Learn more:        pkg help
$ apt update
Get:1 https://termux.net stable InRelease [1720 B]
Get:2 https://termux.net stable/main arm Packages [63.6 kB]
Fetched 65.3 kB in 2s (26.1 kB/s)
Reading package lists... Done
Building dependency tree
Reading state information... Done
All packages are up to date.
$ apt upgrade
Reading package lists... Done
Building dependency tree
Reading state information... Done
Calculating upgrade... Done
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
$ apt install git
Reading package lists... Done
Building dependency tree
Reading state information... Done
git is already the newest version (2.18.0).
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
$ apt install python3-pip
Reading package lists... Done
Building dependency tree
Reading state information... Done
E: Unable to locate package python3-pip
$ pip3 install rsa
No command 'pip3' found, did you mean:
 Command 'pico' from package 'alpine'
 Command 'php' from package 'php'
 Command 'pick' from package 'pick'
 Command 'pil' from package 'picolisp'
 Command