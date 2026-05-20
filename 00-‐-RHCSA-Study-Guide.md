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
   ```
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
      the new installed lab vm to your know_hosts. Just respond "yes"



[^1]: I'm not sure about it just making a polite guess here ;), hit me 
      if you have more data about it. I love try new things.
