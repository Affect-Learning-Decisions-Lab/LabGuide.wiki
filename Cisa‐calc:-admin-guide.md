# Cisa-calc: admin guide

## System specifics

## Space management

### Monitor file space usage

Overview of space usage on filesystem as a whole
```bash
df -h
```

Disk usage of specific directory
```bash
sudo du -sh /path/to/directory
```

Disk usage of all files and directories in current directory
```bash
cd /mnt/ccshare/
sudo du -sh ./*
```

### Clear space

1. Clean repos
    ```bash
    apt-get clean # DOUBLE-CHECK BEFORE USING THIS
    ```

2. Remove logs from `/var/log` and `/tmp`
    ```bash
    sudo find /var/log -mtime +730 -exec rm -rf {} \
    ```

## Creating new users and groups

> [!CAUTION]
> Every user or group created on one server must also be created on all others. If several users/groups are created in one go, they must be created **IN THE SAME ORDER** on all servers in order to ensure that the numeric UID/GIDs are the same on all servers. If not, permissions for one user will apply to another and vice-versa.

> [!IMPORTANT]  
> Changing ownership of files/directories in the ccshare folder should be done from cisa-calc2, where ccshare is located at `/mnt/data/ccshare` (is this still the case?). Ownership preservation through cisa-calc is only guaranteed in the ccshare/ folders or in the link to it that I have put in everyone's home folder.

### Users

1. Create users on each of the servers in the same order
    ```bash
    sudo adduser <user>
    sudo passwd <user> thisisatemporarypassword
    ```

2. Create a home folder with `drwx------` permissions for each user
    ```bash
    sudo mkdir /mnt/ccshare/<user>
    sudo chown <user>:<user> /mnt/ccshare/<user>
    chmod 775 /mnt/ccshare/<user>
    ```

3. Create a symlink to the shared partition in the home folder of each user in each server
    ```bash
     sudo ln -s /mnt/ccshare/<user> /home/<user>/ccshare # For cisa-calc2
     sudo ln -s /mnt/ccshare/<user> /home/<user>/ccshare # For cisa-calc
    ```

4. Make sure users can write from one server to another  
   1. From cisa-calc2:
    ```bash
    # Create RSA key pair
    ssh-keygen -t rsa # Hit enter when prompted for passphrase if you do not want to use one

    # Copy the public key to cisa-calc
    ssh-copy-id cisa-calc # Is this sufficient or should it be the whole address?
    ```

    2. Repeat steps from cisa-calc3 (does this also need to be done for other combinations? e.g. from cisa-calc2 to cisa-calc?

### Groups

1. Create new group
    ```bash
    # Add new group compel
    sudo groupadd <newgroup>

    # Check GID is the same on all servers
    getent group | grep <newgroup>
    ```

(2. Create group folder in `/mnt/data/ccshare`)?

3. Add user to group
    ```bash
    # Add <user> to <group>
    sudo usermod -aG <group> <user>

    # Check if it worked
    grep <group> /etc/group

    # <user> can also check
    groups # Will only work in a new session
    ```
