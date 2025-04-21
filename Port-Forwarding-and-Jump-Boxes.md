Port Forwarding

```
set nat destination rule 8 description 'HTTP to Nginx'
set nat destination rule 8 destination port 80
set nat destination rule 8 inbound-interface eth0
set nat destination rule 8 protocol tcp
set nat destination rule 8 translation address 172.16.50.3
set nat destination rule 8 translation port 80
commit
save
```

SSH to Jump

```
set firewall name WAN-to-DMZ rule 2 action accept
set firewall name WAN-to-DMZ rule 2 description "SSH Cpabilities"
set firewall name WAN-to-DMZ rule 2 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 2 destination port 22
set firewall name WAN-to-DMZ rule 2 protocol tcp
set nat destination rule 2 description 'SSH to Jump'
set nat destination rule 2 destination port 22
set nat destination rule 2 inbound-interface eth0
set nat destination rule 2 protocol tcp
set nat destination rule 2 translation address 172.16.50.4
set nat destination rule 2 translation port 22
commit
save
```

SSH Keygen

```
ssh-keygen -f .\.ssh\jump-james
type C:\Users\jnicholls\.ssh\jump-james.pub | ssh james@10.0.17.124 "cat >> key"
```

Reflection:

The part of this assignment that gave me issues was the wazuh agent portion. This is because putting an agent on the box that is running the manager will mess up the entire manager.