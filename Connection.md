# SSH config

```
Host unitree_up
	HostName 192.168.123.161
	User unitree
	IdentityFile ~/.ssh/id_rsa
Host unitree_nx
	HostName 192.168.123.12
	User unitree
	IdentityFile ~/.ssh/id_rsa
	ProxyJump unitree_up
```