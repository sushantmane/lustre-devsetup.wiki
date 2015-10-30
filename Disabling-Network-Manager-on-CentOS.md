Disabling Network Manager on CentOS
===================================

#### Verify Network Manager is currently enabled using the chkconfig command.

```bash
 chkconfig --list NetworkManager
```

#### Ensure that the Network Manager service is stopped using the service command.

```bash
 service NetworkManager stop
```

#### Ensure that the Network Manager service is disabled using the chkconfig command.

```bash
 chkconfig NetworkManager off
```

Open each interface configuration file on the system in a text editor. 
Interface configuration files are found in the /etc/sysconfig/network-scripts/ directory
and have names of the form ifcfg-X where X is replaced by the name of the interface.

In each file ensure that the NM_CONTROLLED configuration key is set to no and the ON_BOOT configuration key is set to yes.


```bash
	NM_CONTROLLED=no
	ONBOOT=yes
```

This action ensures that the standard network service will take control of the interfaces and automatically activate them on boot.


#### Ensure that the network service is started using the service command.


```bash
 service network start
```

#### Ensure that the network service is enabled using the chkconfig command.

```bash
 chkconfig network on
```