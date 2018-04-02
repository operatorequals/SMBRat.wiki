The *SMB Share* develops a directory structure like below:

```
	Share/
	|
	\--Project1/
	|	|
	|	\--<Hostname1>-<Username>-<MAC_ADDRESS1>/
        |                            |
        |                            \-- sysinfo.dat
        |                            \-- checkin.dat
        |                            \-- ping.dat
        |                            \-- history.dat
        |                            \-- exec.dat    # Gets deleted when its contents get executed
        |                            \-- output.dat  # The commands response get logged here
        |                            \-- plugins
        |                                   |
        |                                   \- [...]
        | 
	|	\--<Hostname2>-<Username>-<MAC_ADDRESS2>/
        |                            \-- [...]
	|
	|	\-- [...]
	\--Project2/
		|
		\--<Hostname3>-<Username>-<MAC_ADDRESS3>/
        |                            \-- [...]
	[...]
```


