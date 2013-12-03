The goal of this utility is to safe-delete file in simple and clear cross-platform way. It's not designed
to use native OS backup mechanisms (like Windows recycle bin or Mac OS trash folder).
# Usage
Remove file
```bash
> touch some.file
> trash.py some.file
trash: 'some.file'
    -> '/.../.trash-data/2013/10-October/18-Friday/some.file-wesh25' ... ok
```
Remove directory (empty or not)
```bash
> mkdir some.dir
> touch some.dir/x some.dir/y
> trash.py some.dir
trash: 'some.dir'
    -> '/.../.trash-data/2013/10-October/18-Friday/some.dir-larf33' ... ok
```
Or any combination
```bash
> mkdir some.dir
> touch some.file1 some.file2 some.dir/x some.dir/y
> trash.py some.file* some.dir
trash: 'some.file1'
    -> '/.../.trash-data/2013/10-October/18-Friday/some.file1-u0d8bv' ... ok
trash: 'some.file2'
    -> '/.../.trash-data/2013/10-October/18-Friday/some.file2-nmyaew' ... ok
trash: 'some.dir'
    -> '/.../.trash-data/2013/10-October/18-Friday/some.dir-62yn0e' ... ok
```

# Motivations
* Backup file that may be restored later:
```bash
> ls some.file
some.file
> trash.py some.file
trash: 'some.file'
    -> '/.../.trash-data/2013/10-October/18-Friday/some.file-0wccj5' ... ok
```
File `some.file` moved to `.trash-data` directory in home. Additional subdirectories created: `year`, `month.number-month.name`, `day.number-day.week`. File renamed to `file.name-unique.suffix` to allow multiple files with equal names:
```bash
> touch data
> trash.py data
trash: 'data'
    -> '/.../.trash-data/2013/10-October/18-Friday/data-hmydtq' ... ok
> touch data
> trash.py data
trash: 'data'
    -> '/.../.trash-data/2013/10-October/18-Friday/data-lgs5cy' ... ok
```
* substitute `rm` command in scripts:
 * silent remove (**bad**, user don't know, that file is removed):
```bash
> cat script.sh
rm A
touch A
```
 * confirm remove (**bad**, can be annoying):
```bash
> cat script.sh
rm -i A
touch A
```
 * move to simple backup file (**bad**, file saved in same directory, backup file can exists)
```bash
> cat script.sh
mv A A.back # what if A.back already exist?
touch A
> script.sh
> ls
A
A.back # where it comes from? I don't need it!
```
 * create unique file in separate directory and move without confirmation (**good**):
```bash
> cat script.sh
trash.py A
touch A
> script.sh
trash: 'A'
    -> '/.../.trash-data/2013/10-October/18-Friday/A-v3fxy9' ... ok
```
* 4Fun
 * nice [rm]
(https://github.com/MrMEEE/bumblebee-Old-and-abbandoned/commit/a047be85247755cdbe0acce6f1dafc8beb84f2ac)
usage example

# Warnings
`trash.py` script can produce warning if source and destination devices is differ.
In this case move operation may be slow, because move is combination of copy and remove: 
```
Warning: '.../some.file' (in <XXX> partition) not in HOME partition (/dev/disk0s2), operation may be slow
```