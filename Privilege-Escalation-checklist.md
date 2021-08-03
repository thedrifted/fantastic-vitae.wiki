Linux

1. whoami and id for current user context. /bin/passwd for other user context. Users till 999 is reserved for system application and services in linux. In fedora it's till 499. So 1000 and above are normal users.

2. Enumerating binaries with suid and guid bit set. https://gtfobins.github.io/#. This site is gem to search if a binary can be used to escalate privileges and if yes how if the suid bit is misconfigured.

3. Enumerating scheduled tasks . Cron jobs that are world writable and run as roots. 


4.  Enumerating processes that are running with more privileges. Search for vulnerabilities in the processes. Also look for installed softwares

5. Inside services. Check for route and socket statistics to see if any services are running that is accessible from only inside the system.Also look at iptable files in the file system for weak permissions and see if any file was created using iptables-save command.

6. Look for unmounted disks. /etc/fstab contains details of all the drives mounted on boot. mount command lists all the mounted filesystems. lsblk lists all the disks.

7. driver and kernel exploits. lsmod lists the loaded kernel modules and modinfo shows hte details about the modules. We can use this to look for driver and kernel exploits.