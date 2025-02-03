## Standardizing Time with RSYSLOG

### CentOS 7 and Xubuntu

Comment out this line:

```
# Use default timestamp format
$ActionFileDefaultTemplate ...
```

### Rocky Linux

Comment out this line:

```
# Use default timestamp format
module(load="builtin:omfile" ...)
```