![Tee Command](https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Tee.svg/400px-Tee.svg.png)

### xargs 
Build and execute command lines from standard input. It basically **converts input stream**s into **command line arguments**.

```bash
date | xargs echo
cate filestodelete.txt | xargs rm
```