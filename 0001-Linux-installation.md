# 0001 Linux installation

1. Go to the official distribution download page: http://picat-lang.org/download.html
1. Select the latest release which supports your OS and hardware platform (*), and download the binary installer file:
```
ponyatov@debian:~$ uname -a
Linux debian 4.9.0-11-amd64 #1 SMP Debian 4.9.189-3+deb9u2 (2019-11-11) x86_64 GNU/Linux
```
```sh
$ wget -c -P /tmp/ http://picat-lang.org/download/picat27b12_linux64.tar.gz
```
```
ponyatov@debian:~$ ls -la /tmp/picat*
-rw-r--r-- 1 ponyatov ponyatov 2915068 сен 13 04:02 /tmp/picat27b12_linux64.tar.gz
```

(*) If your system is not supported by the official binary distribution set, you can follow these lessons to make your own custom build:
* [[0004 Raspberry Pi installation]]
* [[0005 Installation from the source code]]