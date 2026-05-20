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