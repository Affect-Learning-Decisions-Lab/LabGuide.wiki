# Cisa-calc: user guide

## Before starting

### Windows

For Windows PCs, install Windows Subsystem for Linux (WSL), which is necessary to use Linux-based tools such as FSL and run standard Linux commands in the terminal (<https://fsl.fmrib.ox.ac.uk/fsl/docs/#/install/windows>)

You can then use Visual Studio Code with the WSL terminal and follow the steps below to connect using SSH and SSHFS.

## Accessing cisa-calc

### SSH

#### macOS/Linux

To connect using SSH:

```bash
# Replace <username> by your username
ssh <username>@cisa-calc.unige.ch # For cisa-calc
ssh <username>@cisa-calc2.unige.ch # For cisa-calc2
ssh <username>@cisa-calc3.unige.ch # For cisa-calc3
```   


> [!NOTE]
> When logging in for the first time, you may get the following message:
><details>
><summary>
> Click to show message
></summary>
>
>```
>The authenticity of host 'cisa-calc2.unige.ch (10.25.96.177)' can't be established.
>ED25519 key fingerprint is SHA256:oPamsljRMAyWfPi2u/AlfDTztBynKP7Thm3Q8ocXAr0.
>This key is not known by any other names.
>Are you sure you want to continue connecting (yes/no/[fingerprint])?
>```
></details>
>
> This is normal, continue with `yes`.


### SSHFS

#### Linux
1. Create mountpoint (i.e., empty directory on which you will mount cisa-calc, named however you would like): 

    ```bash
    cd /home/<username>
    mkdir mountpoint # Or however you want to name the directory
    ```

3. Mount

    ```bash
    # To mount the remote directory /mnt/ccshare/<project>/ on your local /home/<username>/mountpoint/:
    sshfs <username>@cisa-calc3.unige.ch:/mnt/ccshare/<project>/ /home/<username>/mountpoint/
    ```

4. Unmount

    ```bash
    fusermount -u /home/<username>/<mountpoint>
    ```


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

#### Windows

On a Windows PC, two parallel SSHFS mount points will be necessary:

-   Windows (local file system) to access files within Windows file explorer and Windows apps

-   WSL to access files within Linux-based tools like FSL

Note that these two mount points can be set up simultaneously

##### Windows (local file system)

1. Install sshfs-win-manager (user interface) https://github.com/evsar3/sshfs-win-manager (install binary and dependencies: sshfs-win)
2. Setup sshfs-win-manager: create a connection to cisa calc IP/HOST: cisa-calc3.unige.ch port 22 Path: /mnt/ccshare/yourfolder (to mount ccshare)
3. Advanced setting for the connection : *Start up on connect [ON]* - *Try to reconnect [On]*
4. Settings for sshfs-win-manager: *Start up with windows [ON]*

##### WSL

1.  Create mountpoint (i.e., empty directory on which you will mount cisa-calc, named however you would like):

    ``` bash
    cd /mnt/
    sudo mkdir mountpoint # Or however you want to name the directory
    ```

> [!NOTE]
> The mountpoint directory must be created outside of the Windows file system (i.e., i.e., avoid paths under `/mnt/c`, such as `/mnt/c/Users/<username>`) to prevent compatibility issues

2.  Change the mountpoint directory permissions

    ``` bash
    chown -R <username>:<username>/mnt/mountpoint #replace <username> by your WSL username
    ```

    Then the mount and unmount steps are identical to Linux

3.  Mount

    ``` bash
    # To mount the remote directory /mnt/ccshare/<project>/ on your local /mnt/<mountpoint>/:
    sshfs <username>@cisa-calc3.unige.ch:/mnt/ccshare/<project>/ /mnt/<mountpoint>/
    ```

4.  Unmount

    ``` bash
    fusermount -u /mnt/<mountpoint>
    ```

### Changing your password

### Optional: setting up an SSH key

Using an SSH key to log in to cisa-calc is more secure and will allow you to connect through SSH or SSHFS without having to enter your password every time. 

[Steps to create an RSA key pair:](https://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/)

1. Create RSA key pair on your local computer (laptop/desktop)

    ```bash
    # If $HOME/.ssh does not already exist
    mkdir -p $HOME/.ssh # Create the directory
    chmod 0700 $HOME/.ssh # Change permissions

    # Create key pair
    ssh-keygen -t rsa # Hit enter when prompted for passphrase if you do not want to use one
    ```

2. Install the public key in remote server  
    ```bash
    ssh-copy-id -i $HOME/.ssh/id_rsa.pub <username>@cisa-calc.unige.ch
    ```

    Repeat this step for each cisa-calc node:
    ```bash
    ssh-copy-id -i $HOME/.ssh/id_rsa.pub <username>@cisa-calc2.unige.ch
    ssh-copy-id -i $HOME/.ssh/id_rsa.pub <username>@cisa-calc3.unige.ch
    ```

3. Test it
    ```bash
    ssh <username>@cisa-calc.unige.ch
    ```

    You should now be able to connect (from the computer you executed steps 1 and 2 on) to cisa-calc without entering your password. Repeat the whole procedure if you want to enable access from a different computer.

### Optional: creating aliases 

Aliases can be thought of as shortcuts for complete commands: you can choose any string to act as a substitute for a full command, which is very convenient for commands you use often.


<details>

<summary>Examples of aliases you might want to use</summary>

##### Connecting with ssh
    
```bash
# Replace <username> with your username
alias cisa='ssh <username>@cisa-calc.unige.ch'
alias cisa2='ssh <username>@cisa-calc2.unige.ch'
alias cisa3='ssh <username>@cisa-calc3.unige.ch'
```

##### Mounting with sshfs

```bash
# Replace <variables> with whatever is appropriate
# macOS
alias <project>='sshfs -o defer_permissions <username>@cisa-calc3.unige.ch:/mnt/ccshare/<project>/ /Users/<username>/<mountpoint>/'
alias unmountfuse='unmount /Users/<username>/<mountpoint>/'
    
# Linux
alias <project>='sshfs <username>@cisa-calc3.unige.ch:/mnt/ccshare/<project>/ /home/<username>/<mountpoint>/'
alias unmountfuse='fusermount -u /home/<username>/<mountpoint>'

# WSL
alias <project>='sshfs <username>@cisa-calc3.unige.ch:/mnt/ccshare/<project>/ /mnt/<mountpoint>/'
alias unmountfuse='fusermount -u /mnt/<mountpoint>/'

```
    
##### Miscellaneous
```bash
alias cd.='cd ..'
alias cd..='cd ../../'
alias cd...='cd ../../../'
alias cd.4='cd ../../../../'
alias cd.5='cd ../../../../../'
alias hist='history'
alias lsl='ls -lh'
alias lsa='ls -lha'    
```

##### Slurm
```bash
# Detailed sinfo
alias si="sinfo -o '%8P %10n %.11T %.4c %.8z %.6m %12G %10l %10L %10O %20E' -S '-P'"
# Better squeue
alias sq="squeue --format='%.12i %22j %8u %8T %.7M %.13l %6D %20R %C %m'"
# Better squeue on your jobs only
alias squ="sq -u `id -un`"
# Node usage info
alias jhistory='sacct -u ${USER} --starttime $(date -d "-1 week" +%Y-%m-%d) --format=User,JobID,Jobname,partition,state,exitcode,time,start,end,elapsed,MaxRss,MaxVMSize,nnodes,ncpus,nodelist'
```

</details>


#### Linux & WSL

1. Open `~/.bashrc` with a text editor and insert any alias you would like with the following syntax:
    ```bash
    alias <my_alias>='<command_to_execute>'
    ```

2. For changes in the `~/.bashrc` to take effect, either open a new terminal or source the new configuration file:
    ```bash
    source ~/.bashrc
    ```

#### macOS

> [!NOTE]
> These instructions assume you are using a bash shell, which is no longer the default on macOS.

1. Create a `.bash_profile` file in your home folder if it doesn't already exist. This is a configuration file for the shell.
    ```bash

    touch ~/.bash_profile
    ```

2. Open `~/.bash_profile` with a text editor and insert any alias you would like with the following syntax:
    ```bash
    alias <my_alias>='<command_to_execute>'
    ```

3. For changes in the `~/.bash_profile` to take effect, either open a new terminal or source the new configuration file:
    ```bash
    source ~/.bash_profile
    ```

## Slurm

Monitor memory usage:

```bash
free -m
```

## Conda

1. To use conda, you must be in the `anaconda3` group. To check whether you are in the group, type:

```bash
groups
```

If `anaconda3` doesn't appear in the list, contact an admin.

2. Once you are in the `anaconda3` group, you will have to initiate conda **once** on **each** server you intend to use conda on:

```bash
source /opt/anaconda3/bin/activate 
conda init
source ~/.bashrc
```

You are now ready to use conda!


> [!WARNING]  
> Keep in mind that environments are shared among all cisa-calc users. Feel free to use any environment, but please do not modify others' environments. Instead, clone the environment (`conda create --name myclone --clone myenv`) and modify your copy.

## Apptainer

Apptainer is more convenient than Docker permission-wise and can run any Docker container.

1. Find your container at [Docker Hub](https://hub.docker.com/)

2. Pull the container
    ```bash
    apptainer pull docker://<author>/<container>:<version>
    ```
    
    For example, to pull version `1.1.6` of [`heudiconv` by authors `nipy`](https://hub.docker.com/r/nipy/heudiconv) from Docker Hub:
    
    ```bash
    apptainer pull docker://nipy/heudiconv:1.1.6
    ```
    
    A `<container>_<version>.sif` file will be created where you executed the pull from; this is the container.

> [!IMPORTANT]  
> Always use the same version throughout a project! Pull the latest version when you start using the container, then stick with it.

3. Check the container
    ```bash
    apptainer run <container>_<version>.sif --version
    ```

## Conn toolbox
The CONN toolbox is installed on a shared directory:
`/mnt/lv_share/local/external_toolboxes/conn`

Add CONN to the MATLAB path:
```matlab
addpath('/mnt/lv_share/local/external_toolboxes/conn')
rehash toolboxcache
which conn
 ```
