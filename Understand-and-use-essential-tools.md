# 1. Understand and use essential tools

## 1.1 Access a shell prompt and issue commands with correct syntax

* The standard syntax:

   Where to find it and how to know it? We have a tool called `man` - manual pages for the reference. 
   For the first command to run in a system I recommend start with this one:
   ```
   man man
   ```
   Example: 
   ![man example:](https://github.com/fcasado/rhcsa-labs/blob/main/images/man.png)
   Usually follow the below pattern with command followed by any option, if you see three dots after like bellow means
   it accept more than one option at same time
  
```
command [options]... [arguments]...
```

* Case-Sensitivity:

   Linux take the case sensitivity in account and differentiate the upper case from lower case chars. 
   Example:
   ExecStart is interpreted differently from Execstart
   ls is different from Ls

* Metacharacters:

   The shell (bash, ksh, zsh, etc.) interprets special characters like: * - wildcard for everything,
   ? - any single character and \ - escape characters.
   Example:
   ```
   [padawan@dagobah tmp]$  ls
    file0.txt   file3.txt   file6.txt   file9.txt     report2.log   report5.log
    file1.txt   file4.txt   file7.txt   report0.log   report3.log  'Space Invaders.mp4'
    file2.txt   file5.txt   file8.txt   report1.log   report4.log
   [padawan@dagobah tmp]$  
   [padawan@dagobah tmp]$  ls *.log
    report0.log  report1.log  report2.log  report3.log  report4.log  report5.log
   [padawan@dagobah tmp]$  
   [padawan@dagobah tmp]$  ls file?.txt
    file0.txt  file2.txt  file4.txt  file6.txt  file8.txt
    file1.txt  file3.txt  file5.txt  file7.txt  file9.txt
   [padawan@dagobah tmp]$  
   [padawan@dagobah tmp]$  ls Space\ Invaders.mp4
    'Space Invaders.mp4'
   ```


 