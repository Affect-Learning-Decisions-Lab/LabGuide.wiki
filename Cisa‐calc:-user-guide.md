# Before starting

# Accessing cisa-calc

## macOS/Linux

### SSH

To connect using SSH:

```bash
# Replace <username> by your username
ssh <username>@cisa-calc.unige.ch # For cisa-calc
ssh <username>@cisa-calc2.unige.ch # For cisa-calc2
ssh <username>@cisa-calc3.unige.ch # For cisa-calc3
```   


> [!NOTE]
> When logging in for the first time, you may get the following message:
>```
>The authenticity of host 'cisa-calc2.unige.ch (10.25.96.177)' can't be established.
>ED25519 key fingerprint is SHA256:oPamsljRMAyWfPi2u/AlfDTztBynKP7Thm3Q8ocXAr0.
>This key is not known by any other names.
>Are you sure you want to continue connecting (yes/no/[fingerprint])?
>```
> This is normal, continue with `yes`.


### SSHFS

#### macOS
1. Install [macfuse](https://github.com/osxfuse/osxfuse/releases/) and [sshfs](https://github.com/osxfuse/sshfs/releases/)
2. Create mountpoint (i.e., empty directory on which you will mount cisa-calc, named however you would like): 

    ```bash
    cd /Users/<username>
    mkdir mountpoint # Or however you want to name the directory
    ```

3. Mount

    ```bash
    # To mount the remote directory /mnt/ccshare/COMPEL/ on your local /Users/<username>/mountpoint/:
    sshfs -o defer_permissions <username>@cisa-calc3.unige.ch:/mnt/ccshare/COMPEL/ /Users/<username>/mountpoint/
    ```
> [!NOTE]
> The `-o defer_permissions` flag is necessary to prevent permission issues

4. Unmount

    ```bash
    umount /Users/<username>/mountpoint/
    ```

### Windows

1. Install sshfs-win-manager (user interface) https://github.com/evsar3/sshfs-win-manager (install binary and dependencies: sshfs-win)
2. Setup sshfs-win-manager: create a connection to cisa calc IP/HOST: cisa-calc3.unige.ch port 22 Path: /mnt/ccshare/yourfolder (to mount ccshare)
3. Advanced setting for the connection : *Start up on connect [ON]* - *Try to reconnect [On]*
4. Settings for sshfs-win-manager: *Start up with windows [ON]*

## Changing your password

## Optional: setting up an SSH key to log in to cisa-calc

Using an SSH key to log in to cisa-calc is more secure and will allow you to connect through SSH or SSHFS without having to enter your password every time. 

[Steps to create an RSA key pair:](https://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/)

1. Create key pair  
    The following will create an RSA key pair on your local computer (laptop/desktop):

    ```bash
    # If $HOME/.ssh does not already exist
    mkdir -p $HOME/.ssh # Create the directory
    chmod 0700 $HOME/.ssh # Change permissions

    # Create key pair
    ssh-keygen -t rsa
    ```

2. Install the public key in remote server  
    ```bash
    ssh-copy-id -i $HOME/.ssh/id_rsa.pub <username>@cisa-calc.unige.ch
    ```

    You will need to repeat this step for each cisa-calc node:
    ```bash
    ssh-copy-id -i $HOME/.ssh/id_rsa.pub <username>@cisa-calc2.unige.ch
    ssh-copy-id -i $HOME/.ssh/id_rsa.pub <username>@cisa-calc3.unige.ch
    ```

3. Test it
    ```bash
    ssh <username>@cisa-calc.unige.ch
    ```

    You should now be able to connect (from the computer you executed step 1 on) to cisa-calc without entering your password. You will have to repeat the whole procedure if you want to enable access from a different computer.

## Optional: creating aliases 
- macOS: select bash shell by default
- make a `.bash_profile` in home folder (e.g., `/Users/lavinia`) for aliases (equivalent to `.bashrc` on Linux but Mac will only load `.bash_profile`)
- strongly recommend making aliases for all the ssh/sshfs you regularly do, e.g.:
    ```bash
    # Connecting with ssh
    alias cisa='ssh lavinia@cisa-calc.unige.ch'
    alias cisa3='ssh lavinia@cisa-calc3.unige.ch'

    # Mounting with sshfs
    # Mac
    alias compel='sshfs -o defer_permissions lavinia@cisa-calc3.unige.ch:/mnt/ccshare/COMPEL/ /Users/lavinia/mountpoint/'
    alias unmountfuse='unmount /Users/lavinia/mountpoint'
    # Linux
    alias compel='sshfs lavinia@cisa-calc3.unige.ch:/mnt/ccshare/COMPEL /home/lavinia/mountpoint'
    alias unmountfuse='fusermount -u /home/lavinia/mountpoint'
    ```