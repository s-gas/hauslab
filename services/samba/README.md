# samba

SMB file sharing service (`smbd.service`).

## Configuration

The service is configured to share only the home directories with write permissions.

The configuration file is `/etc/samba/smb.conf`. The `[homes]` section is configured as follows:

```bash
[homes]
   comment = Home Directories
   browseable = no
   read only = no
   create mask = 0700
   directory mask = 0700
   valid users = %S
```
