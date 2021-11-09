Welcome to the proxmox_notes wiki!

Provisioning new machines from a template

Update

### Update Hostname

- ```sudo vi /etc/hostname```
- ```sudo hostname <hostname>```
- Logout and log back into terminal

### Configure IP<sup>[1](#References)</sup>

- ```sudo vi /etc/netplan/99_config.yaml```
- ```
  network:
    version: 2
    renderer: networked
    ethernet:
      enp3s0:
        dhcp4: true 
```

- ``` sudo netplan apply ```

### Fix vim
- ```touch ~/.vimrc```

## References
1. https://ubuntu.com/server/docs/network-configuration

