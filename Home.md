## Provisioning new machines from a template

### Update Hostname

```sudo vi /etc/hostname```

```sudo hostname <hostname>```

Logout and log back into terminal

### Configure IP<sup>[1](#References)</sup>

```
sudo vi /etc/netplan/99_config.yaml
```

```
  network:
    version: 2
    renderer: networked
    ethernet:
      enp3s0:
        dhcp4: true 
```

```
sudo netplan apply
sudo dhclient -r <interface>
sudo dhclient <interface>
```

### Fix vim
- ```touch ~/.vimrc```

## Resize Disk <sup>[2](#References)</sup>

### Step 1: Increase disk size on Proxmox Host

```
# qm resize <vmid> <disk> <size>
> qm resize 102 scsi0 +50G
```

### Step 2: Increase filesystem partition disk size on Guest OS

- Identify partition to increase

```fdisk -l /dev/vda | grep ^/dev```

- Use partition manager like gparted here to resize the partition:
```
parted /dev/vda
(parted) print
Warning: Not all of the space available to /dev/vda appears to be used, you can
fix the GPT to use all of the space (an extra 268435456 blocks) or continue
with the current setting? 
Fix/Ignore? F 
(parted) resizepart 3 100%
(parted) *quit*
```

- Verify 
```
fdisk -l /dev/vda | grep ^/dev
```

## References
1. https://ubuntu.com/server/docs/network-configuration
2. https://pve.proxmox.com/wiki/Resize_disks

