## Create

```bash

tar [-] A --catenate --concatenate | c --create | d --diff --compare | 
    --delete | r --append | t --list | --test-label | u --update | 
    x --extract --get [options] [pathname ...]

#or 

tar -cvf archive.tar file1

tar -zcvf data.tar data
```
## Extract

```bash
tar -xvf archive.tar 
```

Where:<br/>
c :- Create a tar file <br/>
v :- Verbose mode <br/>
z :- Gzipped File<br/>
f :- Use the following tar archive for the operation<br/>


You can use “w” option to confirmation before adding every files into archive.

```bash
tar -cvw -f data.tar data
```

## Listing added files
```bash
tar -t -f dist.tar
```
where <br/>
**t, --list** -	List the contents of an archive.<br/>
**-f, --file=ARCHIVE**	Use archive file (or device) ARCHIVE.

## Adding Files Into Existing Archives

```bash
$  tar -rv -f dist.tar newfile.txt
```
where <br/>
**r, --append**	 --- Append files to the end of a tar archive

