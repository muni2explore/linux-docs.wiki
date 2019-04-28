# List Drives

```
diskutil list
```

# Format Drive

```
diskutil eraseDisk JHFS+ Transfer disk2
```

```
diskutil unmountDisk /dev/disk2
```

# Create Bootable Drive
```
sudo dd if=/Users/mayothi/Downloads/ubuntu-18.04.2-desktop-amd64.iso of=/dev/rdisk2 bs=1m

```
Wait for sometime.It will show popup, don’t click either of Initialize, Ignore or Eject just now. 
# Eject Drive
```
diskutil eject /dev/disk2
```

Finally click Ignore in popup.

