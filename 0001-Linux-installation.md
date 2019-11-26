# 0001 Linux installation

#### 1. Go to the official distribution download page: http://picat-lang.org/download.html
#### 2. Select the latest release which supports your OS and hardware platform (*), and download the binary installer file:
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

#### 3. Unpack installation to your home directory:
```sh
$ cd ~
~$ tar zx < /tmp/picat27b12_linux64.tar.gz
```
```
ponyatov@debian:~$ ls -la Picat/
total 4412
drwxr-xr-x   5 ponyatov ponyatov    4096 Nov 26 13:23 .
drwxr-xr-x 250 ponyatov ponyatov   12288 Nov 26 13:23 ..
-rwxr-xr-x   1 ponyatov ponyatov    3540 Sep 11 18:22 README
drwxr-xr-x   2 ponyatov ponyatov    4096 Sep 11 18:31 doc
drwxr-xr-x   9 ponyatov ponyatov    4096 Sep 11 18:24 exs
drwxr-xr-x   2 ponyatov ponyatov    4096 Sep 11 18:34 lib
-rwxr-xr-x   1 ponyatov ponyatov 4485024 Sep 13 04:00 picat
```
##### [Official binary distribution has ill access rights](https://groups.google.com/forum/#!topic/picat-lang/jYWNIpUIB2U), it is good to fix it manually:
```sh
~$ chmod -x ~/Picat/README ~/Picat/doc/*
```
##### Your system must provide all dynamic libraries required to `Picat` runtime run:
```
ponyatov@debian:~/Picat$ ldd picat 
        linux-vdso.so.1 (0x00007ffe6f19f000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f2017247000)
        libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f2016ec5000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f2016bc1000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f20169aa000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f201660b000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f2017464000)
```

#### 4. It is good to have a separate `doc/` directory for manuals:
```sh
$ cd ~/Picat/doc
~/Picat/doc$ mkdir tex ; mv *.tex tex/
~/Picat/doc$ wget -c -O book.pdf http://picat-lang.org/picatbook2015/constraint_solving_and_planning_with_picat.pdf
```
```
ponyatov@debian:~/Picat/doc$ ls -la
-rw-r--r-- 1 ponyatov ponyatov 735205 Feb  4  2019 book.pdf
-rw-r--r-- 1 ponyatov ponyatov 407277 Sep 11 18:31 get_started.pdf
-rw-r--r-- 1 ponyatov ponyatov 972685 Sep 13 01:02 picat_guide.pdf
drwxr-xr-x 2 ponyatov ponyatov   4096 Nov 26 13:42 tex
```

Also, you can [[0006 Install uPicat microlearning platform]] locally to use it interactively on your local workstation.

#### 5. Environment setup

To run `picat` you must configure some environment variables in your user profile:

```
ponyatov@debian:~$ grep env .profile 
. ~/.setenv
ponyatov@debian:~$ grep env .xsessionrc 
. ~/.setenv
```
```
ponyatov@debian:~$ grep -i picat .setenv 
# Picat
export PICATPATH=$HOME/Picat
export PATH=$PICATPATH:$PATH
```

#### 6. Check installation

```
ponyatov@debian:~$ . ~/.setenv 
ponyatov@debian:~$ which picat
/home/ponyatov/Picat/picat
ponyatov@debian:~$ picat --version
Picat version 2.7b12
```

<hr>
Next:

* [[000F picat run]]
