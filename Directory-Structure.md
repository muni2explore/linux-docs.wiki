[Tesseract Documents](https://github.com/tesseract-ocr/tesseract/wiki)

[OCR on OS X with tesseract](https://gist.github.com/henrik/1967035)

```bash
# install imagemagick
brew install imagemagick

brew install tesseract

# list available languages
tesseract --list-langs

# Install more languages
brew install tesseract-lang

# Make sure the input image is a grayscale .tif and fairly large. ~500x150 was too small, while ~2000*500 worked very well.
convert input.png -resize 400% -type Grayscale input.tif

# OCR it. The default language is English. Language codes are 3 chars per man tesseract & this creates output.txt
tesseract -l eng input.tif output
```
|Section | Meaning |
|---|---|
| [THING] | THING is optional. |
| &#x3C;THING&#x3E; | THING is mandatory (required) |
| THING ... |  THING can be repeated (limitlessly) |
| THING1 or THING2 | Use THING1 OR THING2. Not Both. |
| THING | [Notice the Italics] Replace THING with whatever is appropriate. |



```bash
#!/bin/sh
for file in ./*.png; do
    filename=$(basename -- "$file")
    filewithoutext="${filename%.*}"
    echo "$filename  -----" "----- $filewithoutext"
    convert $file -resize 400% -type Grayscale $filewithoutext.tif
    tesseract -l eng $filewithoutext.tif $filewithoutext
    # convert input.png -resize 400% -type Grayscale input.tif
done
```

```bash
echo 
cal
cal 2020 
cal -y
# Open terminal shortcut
# Cmd + Option + T
# Cmd + d
# Cmd + l

date
history
!3 #(To run previously ran command)
!! # (To run previous command)
history -c; history -w; # (Clear Commands History)

# CommandName Options Input
which cal # (which CommandName)
man -k which # search command
man 1 which
```



Common Directories

|   |   |
|---|---|
|/ |“Root, the top of the file system hierarchy.|
| /bin | Binaries and other executable programs. |
| /etc | System configuration files. |
| /home | Home directories. |
| /opt | Optional or third party software. |
| /tmp | Temporary space, typically cleared on reboot. |
| /usr | User related programs. |
| /var | Variable data, most notably log files. |
| /boot | Files needed to boot the operating system. |
| /cdrom | Mount point for CD-ROMs. |
| /cgroup | Control Groups hierarchy. |
| /dev | Device files, typically controlled by theoperating system and the system administrators. |
| /lib | System Libraries. |
| /lib64 | System Libraries, 64 bit. |
| /export | Shared file systems. |
| /home | Home directories. |
| /iost+found | Used by the file system to store recovered files after a file system check has been performed. |
| /media | Used to mount removable media like CD-ROMs. |
| /mnt | Used to mount external file systems. |
| /opt  |Optional or third party software. |
| /proc | Provides info about running processes. |
| /root | The home directory for the root account. |
| /sbin | System administration binaries. |
| /selinux | Used todisplay information about SELinux. |
| /srv | Contains data which is served by the system. |
| /srv/www | Web server files.|
| /srv/ftp | FTP files.|
| /SYS | Used to display and sometimes configure the|
| devices | Known to the Linux Kernel.|
| /tmp | Temporary space, typically cleared on reboot.|
| /usr | User related programs, libraries, and docs. |
| /usr/bin | Binaries and other executable programs.|
| /usr/lib | Libraries.|
| /usr/local | Locally installed software that Is not part of the.|
| base | operating system.|
| /usr/sbin | System administration binaries.|
| /var | Variable data, most notably log files.|
| /var/log | Log files.|

## Application Directory Structures

```
/usr/local/crashplan/bin
/usr/local/crashplan/etc
/usr/local/crashplan/lib
/usr/local/crashplan/log
```

```

* /opt/ave/bin
* /opt/avg/etc
* /opt/ave/lib
* /opt/avg/log
```

```
* /usr/local/bin/myapp
* /usr/local/etc/myapp.conf
* /usr/local/lib/libmyspp.so
```

```
* /opt/google
* /opt/google/chrome
* /opt/google/earth
```

```
* /opt/web-team
* /opt/acme/web-team
* /usr/local/acme/web-team
```

## Most common directories to Know

```
> /bin
> /etc
> /home
> /opt
> /tmp
> /usr
> /var 
```

### What Is the Shell?

- The default interface to Linux

- A program that accepts your commands and
executes those commands

- Also called a command line interpreter

### Command Line Interface vs a GUI

* The command line is more powerful.
* There will always be a command line.
* Server distributions do not include GUIs.
* Desktop distributions have GUIs and CLIs.

## Prompt

```
# normal user
jason@linuxsvr ~]$

# root user
root@linuxsvr:~]|#
```

## Root, the Superuser

* Root Is all powerful.
* Normal accounts can only do a subset of the
things root can do.
* Root access Is typically restricted to system
administrators.
* Root access may be required to to Install,
start, or stop an application.
* Day to day activities will be performed using a
normal account.