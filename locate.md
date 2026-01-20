# Locate for an external drive
Identify & Mount:

Plug in the drive. Use lsblk to find its device name (e.g., /dev/sdb1).

Create a mount point: ```sudo mkdir /mnt/external```.

Mount the drive: ```sudo mount /dev/sdb1 /mnt/external``` (replace /dev/sdb1).

Create Database:

Generate a database for just your external drive:

```sudo updatedb -U /mnt/external -o ~/.external_drive.db```

# Usage
```locate -d ~/.external_drive.db file ```

On a local hard drive:

```locate file```