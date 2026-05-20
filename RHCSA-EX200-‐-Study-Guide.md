# 0. Install a base lab to study

   Assuming that viewer have a computer and basic knowledge to use browser 
   and install virtualization software (Virtual Box, VMware Workstation,
   Virtual Machine Manager, Xen, LXC, etc.), in case need help send a message.

## 0.1 - Virtualization software

   Choose the one you have more familiarity or choose a new one to learn
   new cool stuff. I choosed the KVM/QEMU with VMM (Virtual Machine 
   Manager) due to seems more likely with we'll have on underline 
   supporting the exam[^1].

   For install instructions and reference see [Virtual Machine Manager](https://virt-manager.org)

## 0.2 - Install Red Hat Enterprise Linux 10

   The first step is download the install iso to create your lab. There is some 
   options to download from clones and original distro, to install the original you
   can create a developer account in [Red Hat site](https://developer.redhat.com) and
   download a trial version, or download [Rock Linux](https://rockylinux.org), 
   download [AlmaLinux OS](https://almalinux.org) and etc.
   
   Example:
   * [Install Red Hat Enterprise Linux 10.1](https://youtu.be/Gp0TVTpjY-o)

## 0.3 - Connection

   To connect to newly installed system you can use the console connection 
   provided in VMM just double clicking in the machine name will open the
   console. You can connect via SSH using your hosting machine via Putty,
   ssh, etc.
   To find the IPv4 assigned to you new VM you can check from console after
   login with `ip address` command or from the hosting machine use the 
   command `virsh net-dhcp-leases default`.

   Example:
   ```bash
[learner@tython ~]$  sudo virsh net-dhcp-leases default
[sudo] password for learner: 
 Expiry Time           MAC address         Protocol   IP address           Hostname   Client ID or DUID
------------------------------------------------------------------------------------------------------------
 2026-05-20 12:43:22   52:54:00:63:75:c4   ipv4       192.168.122.253/24   -          01:52:54:00:63:75:c4

[learner@tython ~]$  

   ```
   To connect via ssh to above IPv4, assuming the user you create during the install process is `padawan`, use:
   ```
   ssh padawan@192.168.122.253
   ```
   *  In the first time you connect it will ask you if want to continue, it's because it add the fingerprint of
      the new installed lab vm to your know_hosts. Just respond "yes" and proceed with the password you choose
      during the installation process.
      Full first login example:
      ```
         [learner@tython ~]$   ssh padawan@192.168.122.253
         The authenticity of host '192.168.122.253 (192.168.122.253)' can't be established.
         ED25519 key fingerprint is: SHA256:9sABvEfN1jI+jcI4dIm4ykw5+/f3aH29JQJUqIu72bw
         This key is not known by any other names.
         Are you sure you want to continue connecting (yes/no/[fingerprint])? **yes**
         Warning: Permanently added '192.168.122.253' (ED25519) to the list of known hosts.
         padawan@192.168.122.253's password: 
         Register this system with Red Hat Insights: rhc connect
         
         Example:
         \# rhc connect --activation-key <key> --organization <org>
         
         The rhc client and Red Hat Insights will enable analytics and additional
         management capabilities on your system.
         View your connected systems at https://console.redhat.com/insights
         
         You can learn more about how to register your system 
         using rhc at https://red.ht/registration
         [padawan@localhost ~]$ 

      ```



[^1]: I'm not sure about it just making a polite guess here ;), hit me 
      if you have more data about it. I love try new things.


# 1. Understand and use essential tools

## 1.1 Access a shell prompt and issue commands with correct syntax

   To access a shell prompt you need to login on you system as before via console (VMM)
   or ssh (openssh-client, Putty)  and provide the username and host address.
   Example from openssh-client:
   ```
   ssh username@host_address
   ```
   After login we can test some commands and make some fun.

### Essential Content

* The standard commands syntax:

   Where to find it and how to know it? We have a tool called `man` - manual pages for the reference. 
   For the first command to run in a system I recommend start with this one:
   ```
   man man
   ```
   Example: 
   ![man example:](https://github.com/fcasado/rhcsa-labs/blob/main/images/man.png)


   Usually the commands follow the below pattern with command followed by any option, if you see three dots after like bellow means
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


## 1.2 Use input-output redirection (>, >>, |, 2>, etc.)

   In shell we can leverage the redirection to feed commands, files, logs and etc. This makes easy to
   work with complex commands that can handle large amounts of data.
   
   We have the follow channels:

    stdin  (0)  - Standard input, usually the keyboard.
    stdout (1)  - Standard output, shows the out of success command.
    stderr (2)  - Standard error, shows the error messages of system.

   Main redirection operators:

  |  Operator  |  Function                   |   Description                          |
  |:----------:|:----------------------------|----------------------------------------|
  | >          | Redirect output             | Write the stdout in a file or replace an existing content file.                                                                |
  | >>         | Attach output               | Append the stdout to the end of a file |
  | <          | Redirect input              | Feed a command using the content of a file |
  | 2>         | Redirect output error       | Send the stderr to a file              |
  | 2>&1       | Merge outputs stdout\|stderr | Merge the stderr and stdout to same flow |
  | &>         | Shortcut merge              | Redirect the stderr and stdout to overwrite a file |
  | \|         | Pass-through                | Feed the output of a command to a next command |

 * Examples:

   ```
   ls > file_list.txt
   echo "Fernando Casado" >> name_list.txt
   ls -absurd_option 2> error_list.txt
   wc -l < name_list.txt
   my_script.sh >/dev/null 2>&1
   grep nologin /etc/passwd | wc -l
   ``` 






