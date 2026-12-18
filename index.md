# Arch Linux Virtual Machine Installation

**Student:** Andrew Griffin  
**Operating System:** Arch Linux  
**Virtualization Software:** Oracle VirtualBox  
**Desktop Environment:** LXQt  
**Shell:** Zsh  
**Bootloader:** systemd-boot  

---

# 1. Introduction

For this assignment, I manually installed and configured Arch Linux inside an Oracle VirtualBox virtual machine.

The purpose of this project was to demonstrate my understanding of Linux installation, administration, networking, user management, and customization.

Unlike installing a preconfigured operating system, Arch Linux required me to manually configure the disk partitions, filesystems, operating system packages, bootloader, desktop environment, and user accounts.

I followed the official Arch Linux installation guide without using the automated `archinstall` command.

I chose LXQt as my desktop environment because it provides a lightweight graphical interface without requiring as many system resources as some larger desktop environments.

My final configuration includes:

- Arch Linux
- LXQt desktop environment
- systemd-boot
- Zsh shell
- OpenSSH
- NetworkManager
- Firefox
- Two user accounts with sudo permissions
- Customized terminal colors
- Shell aliases
- An AUR package

During installation, I encountered multiple problems that required additional troubleshooting.

This documentation records my installation process, the commands used, configuration choices, and solutions to those problems.

---

# 2. Virtual Machine Configuration

I used Oracle VirtualBox to create my Arch Linux virtual machine.

## Virtual Machine Settings

| Component | Configuration |
|-----------|---------------|
| Operating System | Arch Linux |
| Virtualization Software | VirtualBox |
| System Architecture | x86_64 |
| RAM | 4096 MB [VERIFY] |
| Processors | 2 [VERIFY] |
| Virtual Disk | 40 GB [VERIFY] |
| Disk Format | VDI [VERIFY] |
| Network Adapter | NAT [VERIFY] |
| Firmware | UEFI |
| Desktop Environment | LXQt |

I downloaded the official Arch Linux ISO from the Arch Linux website.

I attached the ISO to the virtual optical drive and started the VM.

Because my installation uses systemd-boot, I configured VirtualBox to boot using UEFI.

After starting the installation environment, I was presented with the Arch Linux terminal.

---

# 3. Initial System Checks

Before installing Arch Linux, I verified that the VM was configured correctly.

## Verify UEFI

```bash
cat /sys/firmware/efi/fw_platform_size
```

**Purpose:** Checks whether the system booted using UEFI firmware.

The command returned:

```text
64
```

This confirmed that the system was running in 64-bit UEFI mode.

## Verify Internet Connectivity

```bash
ping -c 4 archlinux.org
```

**Purpose:** Tests network connectivity by sending four packets to the Arch Linux website.

Network connectivity was necessary because Arch downloads installation packages from online repositories.

## Check System Time

```bash
timedatectl
```

**Purpose:** Displays system time and synchronization information.

Correct system time is important for package verification.

---

# 4. Disk Partitioning

After verifying the installation environment, I configured the virtual hard drive.

## Identify the Disk

```bash
lsblk
```

**Purpose:** Lists available block devices and partitions.

My virtual hard drive was identified as:

```text
/dev/sda
```

## Open the Partition Editor

```bash
fdisk /dev/sda
```

**Purpose:** Opens the disk partitioning utility.

I created a GPT partition table using:

```text
g
```

I then created two partitions.

## EFI Partition

The first partition was created for UEFI boot files.

Approximate partition size:

```text
1 GB
```

Partition:

```text
/dev/sda1
```

I assigned this partition the EFI System type.

## Root Partition

The second partition used the remaining disk space.

Partition:

```text
/dev/sda2
```

This partition stores the Arch Linux operating system and installed software.

## Save the Partitions

Inside fdisk, I used:

```text
w
```

**Purpose:** Saves the partition table changes.

### My Partition Layout

| Partition | Filesystem | Purpose |
|-----------|------------|---------|
| /dev/sda1 | FAT32 | EFI boot files |
| /dev/sda2 | ext4 | Linux root filesystem |

---

# 5. Formatting the Filesystems

After partitioning, I formatted the filesystems.

## Format the EFI Partition

```bash
mkfs.fat -F 32 /dev/sda1
```

**Purpose:** Creates a FAT32 filesystem for the EFI partition.

## Format the Root Partition

```bash
mkfs.ext4 /dev/sda2
```

**Purpose:** Creates an ext4 filesystem for the Linux root partition.

These commands were used during the initial installation only.

**Important:** Reformatting existing partitions would erase stored data.

---

# 6. Mounting the Partitions

Before installing Arch Linux, I mounted the partitions.

## Mount the Root Partition

```bash
mount /dev/sda2 /mnt
```

**Purpose:** Mounts the Linux root filesystem.

## Create the Boot Directory

```bash
mkdir -p /mnt/boot
```

**Purpose:** Creates the directory used to mount the EFI partition.

## Mount the EFI Partition

```bash
mount /dev/sda1 /mnt/boot
```

**Purpose:** Makes the EFI partition accessible at `/boot`.

## Verify the Mounts

```bash
lsblk -f
```

**Purpose:** Displays filesystem types, identifiers, and mount points.

Correctly mounting the EFI partition became particularly important during troubleshooting.

---

# 7. Installing the Base Operating System

I manually installed the Arch Linux base system using pacstrap.

```bash
pacstrap -K /mnt base linux linux-firmware networkmanager sudo nano zsh openssh git base-devel
```

**Purpose:** Installs Arch Linux and additional software into the mounted filesystem.

The packages included:

| Package | Purpose |
|---------|---------|
| base | Essential operating system components |
| linux | Linux kernel |
| linux-firmware | Firmware files |
| networkmanager | Network configuration |
| sudo | Administrative permissions |
| nano | Terminal-based text editor |
| zsh | Alternative command shell |
| openssh | SSH connectivity |
| git | Git repository management |
| base-devel | Build tools for software packages |

After installing the packages, I generated the filesystem configuration.

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

**Purpose:** Generates filesystem mount entries using UUIDs.

I checked the configuration using:

```bash
cat /mnt/etc/fstab
```

This helped verify that the correct root and EFI filesystems were configured.

---

# 8. Entering the Installed System

After installing the base system, I entered the installed Arch Linux environment.

```bash
arch-chroot /mnt
```

**Purpose:** Changes the root environment so commands can configure the newly installed operating system.

During troubleshooting, I also used:

```bash
arch-chroot -S /mnt
```

This was particularly important when working with systemd-boot and EFI variables.

I learned that running commands inside the temporary Arch Linux installer is not equivalent to running them inside the installed system.

---

# 9. Time Zone and Localization

I configured the system time zone.

```bash
ln -sf /usr/share/zoneinfo/America/Chicago /etc/localtime
```

**Purpose:** Configures the Central Time zone.

I updated the hardware clock configuration.

```bash
hwclock --systohc
```

**Purpose:** Synchronizes the hardware clock settings with the system time.

## Language Configuration

I edited the locale configuration file.

```bash
nano /etc/locale.gen
```

I enabled:

```text
en_US.UTF-8 UTF-8
```

Then generated the locale:

```bash
locale-gen
```

**Purpose:** Generates the configured system locale.

I also configured the default language:

```bash
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

**Purpose:** Sets the system's default language.

---

# 10. Hostname Configuration

I configured my virtual machine's hostname.

```bash
echo "archvm" > /etc/hostname
```

**Purpose:** Assigns a hostname to identify the computer.

I used the following command to verify the hostname:

```bash
hostname
```

An identifiable hostname makes it easier to recognize the system when using terminal commands or network tools.

---

# 11. Root Password Configuration

I configured the root account password.

```bash
passwd
```

**Purpose:** Sets or changes the root account password.

The root account provides administrative control over the operating system.

I did not include my password in this documentation for security reasons.

---

# 12. Bootloader Installation

I selected systemd-boot as my bootloader.

systemd-boot is designed for systems using UEFI firmware.

## Install the Bootloader

```bash
bootctl install
```

**Purpose:** Installs the UEFI boot manager.

## Configure the Bootloader

I edited:

```bash
nano /boot/loader/loader.conf
```

My configuration was:

```text
default arch.conf
timeout 3
console-mode max
editor no
```

This configuration identifies the default boot entry and sets the boot menu timeout.

## Identify the Root Partition UUID

```bash
blkid -s UUID -o value /dev/sda2
```

**Purpose:** Displays the filesystem UUID of the Linux root partition.

The UUID uniquely identifies the root filesystem.

## Configure the Boot Entry

I created or edited:

```bash
nano /boot/loader/entries/arch.conf
```

My configuration followed this structure:

```text
title Arch Linux
linux /vmlinuz-linux
initrd /initramfs-linux.img
options root=UUID=ACTUAL-ROOT-UUID rw
```

The placeholder above represents the actual UUID of my root partition.

I verified the configuration using:

```bash
cat /boot/loader/entries/arch.conf
```

An incorrect UUID during this stage contributed to my boot troubleshooting.

---

# 13. Kernel and Initramfs Configuration

After configuring the bootloader, I verified the Linux kernel files.

```bash
ls /boot/vmlinuz-linux
```

**Purpose:** Checks whether the Linux kernel exists.

I also checked:

```bash
ls /boot/initramfs-linux.img
```

**Purpose:** Verifies the initial RAM filesystem image.

During troubleshooting, I encountered a missing kernel file.

I corrected the EFI mount configuration and reinstalled the Linux kernel.

```bash
pacman -S linux
```

**Purpose:** Installs or reinstalls the Linux kernel package.

I then regenerated the initramfs.

```bash
mkinitcpio -P
```

**Purpose:** Builds the initial RAM filesystem using the installed kernel presets.

Afterward, I verified that both required files existed.

```bash
ls -lh /boot/vmlinuz-linux /boot/initramfs-linux.img
```

This was an important part of resolving the kernel panic.

---

# 14. Desktop Environment Installation

The standard Arch Linux installation does not provide my chosen graphical desktop environment automatically.

I selected LXQt because it is lightweight and provides a familiar graphical interface.

I installed the desktop environment and supporting software.

```bash
pacman -Syu xorg-server lxqt openbox sddm breeze-icons firefox
```

**Purpose:** Installs the graphical display system, LXQt desktop, window manager, login manager, icons, and Firefox.

The software included:

- Xorg graphical display server
- LXQt desktop environment
- Openbox window manager
- SDDM graphical login manager
- Breeze icon theme
- Firefox web browser

## Enable Graphical Login

```bash
systemctl enable sddm
```

**Purpose:** Configures SDDM to start automatically when the system boots.

I verified the configuration using:

```bash
systemctl is-enabled sddm
```

After completing installation and troubleshooting, I successfully started Arch Linux without the installation ISO.

I was able to log in and access the graphical environment.

---

# 15. Creating User Accounts

The assignment required two user accounts:

1. andrew
2. codi

Both accounts needed sudo permissions.

## Create My Account

```bash
useradd -m -G wheel -s /bin/zsh andrew
```

**Purpose:** Creates my user account with a home directory, wheel-group membership, and Zsh as the default shell.

I configured the password using:

```bash
passwd andrew
```

## Create the Codi Account

```bash
useradd -m -G wheel -s /bin/zsh codi
```

**Purpose:** Creates the second user account with the same group membership and shell.

I configured its password using:

```bash
passwd codi
```

## Verify the Accounts

```bash
id andrew
```

```bash
id codi
```

**Purpose:** Displays user identifiers and group memberships.

Both users were intended to belong to the wheel group.

---

# 16. Configuring Sudo Permissions

To allow the two accounts to perform administrative tasks, I configured sudo permissions.

```bash
EDITOR=nano visudo
```

**Purpose:** Safely opens the sudoers configuration file.

I enabled the following rule:

```text
%wheel ALL=(ALL:ALL) ALL
```

This allows authorized members of the wheel group to use sudo.

I verified the configuration using:

```bash
visudo -c
```

**Purpose:** Checks the sudoers configuration for syntax errors.

I also tested sudo using:

```bash
sudo whoami
```

The expected output is:

```text
root
```

---

# 17. SSH Installation and Configuration

For remote access, I installed OpenSSH.

```bash
pacman -S openssh
```

**Purpose:** Installs SSH client and server components.

I enabled the SSH service:

```bash
systemctl enable sshd
```

**Purpose:** Configures the SSH server to start automatically.

I also used:

```bash
systemctl start sshd
```

**Purpose:** Starts the SSH service immediately.

I verified the service using:

```bash
systemctl status sshd
```

I also checked:

```bash
systemctl is-active sshd
```

The expected result is:

```text
active
```

I configured the service to support remote administration of the virtual machine.

---

# 18. Network Configuration

I installed and configured NetworkManager to manage the VM's network connection.

```bash
systemctl enable NetworkManager
```

**Purpose:** Enables automatic network management during startup.

I verified connectivity using:

```bash
ping -c 4 archlinux.org
```

**Purpose:** Tests internet connectivity.

I checked my IP address using:

```bash
ip addr
```

**Purpose:** Displays network interfaces and their assigned addresses.

I also used:

```bash
nmcli device status
```

**Purpose:** Displays the connection status of network devices.

Firefox provided an additional way to verify that the VM had working internet connectivity.

---

# 19. Zsh Shell Configuration

The assignment required a shell other than Bash.

I selected Zsh.

Zsh provides additional customization options, including configurable prompts and command aliases.

I verified the default shell using:

```bash
echo $SHELL
```

The expected output was:

```text
/bin/zsh
```

## Configure the Terminal Prompt

I edited my Zsh configuration:

```bash
nano ~/.zshrc
```

I added:

```bash
autoload -Uz colors
colors

PROMPT='%F{cyan}%n@%m%f:%F{green}%~%f %# '
```

This configuration adds color coding to the terminal prompt.

The username and hostname appear in cyan, while the current directory appears in green.

After saving the changes, I reloaded the shell configuration.

```bash
source ~/.zshrc
```

**Purpose:** Applies the changes to the current Zsh session.

---

# 20. Creating Shell Aliases

I added several aliases to simplify common terminal commands.

These were stored in:

```text
~/.zshrc
```

My aliases were:

```bash
alias ll='ls -la --color=auto'
alias cls='clear'
alias update='sudo pacman -Syu'
alias myip='ip addr'
alias ..='cd ..'
alias home='cd ~'
```

## Alias Explanations

| Alias | Purpose |
|-------|---------|
| ll | Displays detailed directory contents |
| cls | Clears the terminal |
| update | Updates installed Arch packages |
| myip | Displays network interface information |
| .. | Moves to the parent directory |
| home | Returns to the home directory |

After editing the configuration, I ran:

```bash
source ~/.zshrc
```

I tested my aliases using:

```bash
ll
```

```bash
myip
```

```bash
cls
```

Aliases improved my workflow by reducing the amount of typing needed for frequently used commands.

---

# 21. Installing Software From the AUR

The Arch User Repository provides community-maintained package build instructions.

For this assignment, I selected the `yay-bin` package.

## Install Required Build Tools

```bash
sudo pacman -S --needed git base-devel
```

**Purpose:** Installs Git and development tools needed for building AUR packages.

## Download the Package Files

```bash
git clone https://aur.archlinux.org/yay-bin.git
```

**Purpose:** Downloads the AUR package's Git repository.

## Enter the Package Directory

```bash
cd yay-bin
```

**Purpose:** Changes into the downloaded package directory.

## Review the Package Build Instructions

I attempted:

```bash
less PKGBUILD
```

However, the command failed because `less` was not installed.

I used:

```bash
cat PKGBUILD
```

**Purpose:** Displays the package build instructions for review.

## Build and Install the Package

```bash
makepkg -si
```

**Purpose:** Builds the package, installs required dependencies, and installs the resulting package.

I executed this command as a regular user rather than root.

## Verify the Installation

```bash
yay --version
```

**Purpose:** Displays the installed version of yay.

The command successfully returned version information, confirming that the AUR helper was installed.

---

# 22. Problems Encountered and Solutions

One of the most valuable parts of this assignment was troubleshooting problems during installation.

The following sections explain the main issues I encountered and the steps I used to investigate or resolve them.

## Problem 1: Permission Denied While Accessing /dev/sda

### Problem

While attempting to partition the virtual disk, I encountered a permission-denied error.

### Investigation

I checked the current user using:

```bash
whoami
```

I also checked the disk using:

```bash
lsblk
```

### Solution

I verified that I had administrator permissions and used the correct fdisk command.

```bash
fdisk /dev/sda
```

After correcting how I accessed the disk, fdisk opened successfully.

### Lesson Learned

Disk partitioning requires appropriate privileges and correct device paths.

---

## Problem 2: Partition Too Full

### Problem

While installing software, I received:

```text
failed to commit transaction
(not enough free disk space)
```

### Investigation

I checked available space using:

```bash
df -h
```

The temporary environment showed a filesystem of approximately 256 MB.

I checked the hostname:

```bash
hostname
```

The result indicated that I was still running inside `archiso`.

### Solution

I mounted my installed filesystem and entered it using:

```bash
arch-chroot -S /mnt
```

This allowed me to install software into the actual Arch Linux system instead of the temporary installer.

### Lesson Learned

Commands executed in the live installation environment do not automatically modify the installed operating system.

---

## Problem 3: EFI Bootloader Error

### Problem

During bootloader configuration, I encountered an error indicating that the environment was not booted with EFI.

### Investigation

I verified UEFI mode using:

```bash
cat /sys/firmware/efi/fw_platform_size
```

The result was:

```text
64
```

I also inspected the EFI partition mount.

```bash
findmnt /boot
```

### Solution

I confirmed that the EFI partition was mounted and reentered the installed system using:

```bash
arch-chroot -S /mnt
```

I then ran:

```bash
bootctl install
```

The bootloader installation succeeded.

### Lesson Learned

UEFI bootloader configuration depends on the correct firmware environment, mounted EFI partition, and access to EFI variables.

---

## Problem 4: Missing EFI Mount

### Problem

While checking the bootloader files, I received:

```text
No such file or directory
```

The directory `/boot/loader/entries` was unavailable.

### Investigation

I ran:

```bash
findmnt /boot
```

The command initially returned no mount information.

### Solution

I mounted the EFI partition.

```bash
mount /dev/sda1 /boot
```

I verified the mount using:

```bash
findmnt /boot
```

The partition appeared correctly.

### Lesson Learned

The EFI partition must be mounted at the expected location before installing or modifying boot files.

---

## Problem 5: Missing vconsole.conf

### Problem

During initramfs generation, I encountered an error indicating that `/etc/vconsole.conf` was missing.

### Solution

I created the configuration file.

```bash
echo "KEYMAP=us" > /etc/vconsole.conf
```

I verified the file:

```bash
cat /etc/vconsole.conf
```

Then rebuilt the initramfs:

```bash
mkinitcpio -P
```

The rebuild completed successfully.

### Lesson Learned

System configuration files can affect the successful generation of boot-related files.

---

## Problem 6: Emergency Mode

### Problem

After rebooting, the system entered emergency mode.

The screen included messages related to:

```text
Starting initrd.target
```

It also reported that the root account was locked.

### Investigation

I suspected that Arch Linux could not locate or mount the correct root filesystem.

I returned to the installation ISO and checked the partition UUID.

```bash
blkid -s UUID -o value /dev/sda2
```

I also inspected the boot entry.

```bash
cat /mnt/boot/loader/entries/arch.conf
```

### Solution

I backed up the boot configuration and corrected the root UUID.

The corrected entry used the UUID of `/dev/sda2`.

### Lesson Learned

Incorrect boot parameters can prevent Linux from mounting its root filesystem.

---

## Problem 7: Kernel Panic

### Problem

My installation later encountered:

```text
Kernel panic - not syncing
VFS: Unable to mount root fs
```

### Investigation

I examined the boot configuration and checked whether the kernel and initramfs files existed.

```bash
ls /boot/vmlinuz-linux
```

```bash
ls /boot/initramfs-linux.img
```

I discovered that the expected kernel file was missing.

### Solution

I verified that the EFI partition was mounted correctly.

```bash
findmnt /boot
```

I then reinstalled the Linux kernel.

```bash
pacman -S linux
```

I rebuilt the initramfs.

```bash
mkinitcpio -P
```

I verified that the kernel and initramfs files existed.

After completing the boot configuration repairs, my installed Arch Linux system successfully booted without the installation ISO.

### Lesson Learned

The kernel, initramfs, bootloader configuration, and root filesystem must all be configured consistently.

---

## Problem 8: Zsh Configuration Syntax Error

### Problem

After configuring my shell aliases, I received an error similar to:

```text
.zshrc:12: unmatched '
```

### Investigation

I reviewed the configuration file.

```bash
nano ~/.zshrc
```

### Solution

I corrected the quotation marks in the alias definitions.

I verified the syntax using:

```bash
zsh -n ~/.zshrc
```

I then reloaded the configuration.

```bash
source ~/.zshrc
```

### Lesson Learned

Even small syntax errors can prevent shell configuration files from loading correctly.

---

## Problem 9: Missing less Command

### Problem

While reviewing an AUR package, I attempted:

```bash
less PKGBUILD
```

The terminal reported that the command was not found.

### Solution

I used:

```bash
cat PKGBUILD
```

This allowed me to inspect the file without installing another utility.

### Lesson Learned

Linux provides multiple tools that can accomplish similar tasks.

Knowing alternative commands is useful when working with a minimal installation.

---

# 23. Final Verification

After completing the configuration and repairs, I verified the system using the following commands.

## Current User

```bash
whoami
```

## Shell

```bash
echo $SHELL
```

## IP Address

```bash
ip addr
```

## User Accounts

```bash
id andrew
id codi
```

## Sudo Permissions

```bash
sudo whoami
```

## SSH Service

```bash
systemctl status sshd
```

## Shell Aliases

```bash
alias
```

## AUR Package

```bash
yay --version
```

## Internet Connectivity

```bash
ping -c 4 archlinux.org
```

I also verified that Firefox could access websites from the installed Arch Linux desktop.

---

# 24. Final Results

This project gave me hands-on experience with manually installing and configuring a Linux operating system.

I successfully created an Arch Linux virtual machine using Oracle VirtualBox.

The final system was configured with:

- Arch Linux
- UEFI boot
- systemd-boot
- LXQt desktop environment
- SDDM graphical login
- NetworkManager
- Firefox
- Zsh
- OpenSSH
- sudo permissions
- Two user accounts
- Terminal colors
- Shell aliases
- AUR software

The most challenging part of the assignment was configuring the boot process and troubleshooting the kernel panic.

I learned how disk partitions, filesystem UUIDs, the bootloader, and the Linux kernel work together during startup.

I also became more comfortable using terminal commands to investigate errors, modify configuration files, verify services, and repair an operating system.

Overall, this assignment improved my understanding of Linux system administration and demonstrated the importance of documenting installation procedures.

---

# 25. References

1. [Official Arch Linux Installation Guide](https://wiki.archlinux.org/title/Installation_guide)

2. [Arch Linux systemd-boot Documentation](https://wiki.archlinux.org/title/Systemd-boot)

3. [Arch Linux LXQt Documentation](https://wiki.archlinux.org/title/LXQt)

4. [Arch Linux Zsh Documentation](https://wiki.archlinux.org/title/Zsh)

5. [Arch Linux Users and Groups](https://wiki.archlinux.org/title/Users_and_groups)

6. [Arch User Repository Documentation](https://wiki.archlinux.org/title/Arch_User_Repository)

7. [GitHub Pages Documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
