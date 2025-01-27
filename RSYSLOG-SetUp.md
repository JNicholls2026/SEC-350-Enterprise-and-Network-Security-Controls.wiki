### Install Syslog on Web and Log

```
sudo yum install rsyslog

sudo systemctl status rsyslog
```

### Firewall Rules on Log

```
sudo firewall-cmd --permanent --add-port=514/tcp

sudo firewall-cmd --permanent --add-port=514/udp

sudo firewall-cmd --reload
```

### Edit /etc/rsyslog.conf

```
sudo vim /etc/rsyslog.conf
```

Uncomment the Following Lines:

```
# Provides UDP syslog reception
$ModLoad imudp
$UDPServerRun 514

# Provides TCP syslog reception
$ModLoad imtcp
$InputTCPServerRun 514
```

```
sudo systemctl restart rsyslog
```

### New conf File

```
sudo vim /etc/rsyslog.d/sec350.conf

user.notice @172.16.50.5
```

```
sudo systemctl restart rsyslog
```

### Testing

On log01:

```
sudo tail -f /var/log/messages
```

On web01:

```
sudo logger -t test TESTFROMWEB01TOLOG01
```

What the result should be:

![image](https://github.com/user-attachments/assets/ddd20514-aa65-4112-9c3d-7b5a5eea72b5)
