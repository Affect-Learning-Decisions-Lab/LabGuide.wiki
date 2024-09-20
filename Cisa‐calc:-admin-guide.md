# System specifics

# Space management

## Monitor file space usage

```bash
# Overview of all space usage on filesystem as a whole
df -h

# Disk usage of specific directory
sudo du -sh /path/to/directory

# Disk usage of all files and directories in current directory
cd /mnt/ccshare/
sudo du -sh ./*
```

## Clear space

1. Clean repos
    ```bash
    apt-get clean # DOUBLE-CHECK BEFORE USING THIS
    ```

2. Remove logs from `/var/log` and `/tmp`
    ```bash
    sudo find /var/log -mtime +730 -exec rm -rf {} \
    ```