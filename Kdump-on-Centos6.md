#### Install the required packages

```bash
 yum --enablerepo=debug install kexec-tools crash kernel-debug kernel-debuginfo-`uname -r`
```
#### Enable kdump
```bash
 chkconfig kdump on
 service kdump start
```

Reboot machine and make sure that kdump is operational

```bash
 service kdump status
```

Voila! Ready to go!

#### Simulate kernel crash

In order to manually crash kernel, you need to enable the System Request(SysRq) functionality

```bash
 echo 1 > /proc/sys/kernel/sysrq
```

Then, crash the kernel

```bash
 echo c > /proc/sysrq-trigger
```

#### Crash in Action

Invoke crash
```bash
 crash <vmlinux> <vmcore>
```

for example
```bash
 crash /lib/modules/2.6.32.431.17.1.el6_lustre/build/vmlinux /var/crash/127.0.0.1-2015-10-13-12\:16\:42/vmcore
```

#### Running Crash
If you get crash prompt after running crash command, then everything is ok!

Crash Commands

```bash
* bt - displays a kernel-stack backtrace for task
* log - displays the kernel log_buf contents in chronological order
* files - displays information about open files in a context.

* mount - displays information about the currently-mounted filesystems.    
* ps - displays process status for specified, or all, processes in the system.

* net - display various network related data.
```

***

#### References

* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Deployment_Guide/ch-kdump.html 
* http://www.linuxdict.com/wiki/index.php/Configure_kexec/kdump_on_RHEL/CentOS
* http://kb.odin.com/en/10044
* http://linuxsysconfig.com/2013/03/kdump-on-centos-6/