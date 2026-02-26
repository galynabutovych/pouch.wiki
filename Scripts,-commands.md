# Misc
- Connect to remote desktop using RDP during pandemic:
> `alias prdp="xfreerdp /w:1920 /h:1080 /sound:sys:pulse /microphone:sys:pulse /clipboard /d:<domain>  /u:<user> /v:<IP>"`
- Mount NFS folder
> ` mount -o nolock -t nfs <IP>:/vol/<smth> /<dir>`
- Remount rw
> `mount -o remount, rw /`

- Increase volume on Linux
> pavucontrol

- Copy to multiple folders
> echo "folder1 folder2" | xargs -n 1 cp -v file

- Enter BIOS after reboot without playing on a keyboard:
> sudo bootctl reboot-to-firmware yes

- Convert eps to svg
> inkscape file.eps -o file.svg

- Convert dvi to png
> mogrify -format png -density 900 -colorspace sRGB -background transparent -resize 800x700  -gravity center  file.dvi

> `cd /; rpm2cpio <rpm>.rpm  | cpio -iuv`

- If packman is in a deadlock with deps:
`sudo pacman -S --asdeps`

- Find out which package a file belongs to
`pacman -Qo /usr/share/libreoffice/`

- Video
```bash
mkvmerge --split size:20m f.mkv -o fp.mkv 
ffmpeg -i v.mkv -codec copy v.avi
```

```bash
grep -ow 'COMPND' me.pdb | wc -l
```
- grep a dot
```bash
grep -r 0[.]1 *
```
- avg over a column in a text file
```bash
awk '{s+=$1} END {printf "%.16f\n", s/(NR-1)}' f.txt
```

- find files and send to vim
```bash
find . -name "*.txt" | xargs vim -p
```

- Get last N Megabytes from the end of a file
```bash
tail -c 10m dump.lammpstrj > file
```


## 2fa
`go mod edit -replace="rsc.io/2fa=github.com/rsc/2fa"`

`go install rsc.io/2fa@latest`

`~/go/bin/2fa -add github`

`~/go/bin/2fa [github]`


# Git
    `alias gds="git diff --stat=100,80"`
    `alias gd="git difftool -y -t gvimdiff"`
    `alias gdsc="git diff --cached --stat=100,80"`
    `alias gdc="git difftool --cached -y -t gvimdiff"`

Clone over ssh with non-standard port `git clone ssh://user@<server>:<port>//<path>.git`

# Code
Some old c scope aliases.

    alias finds="rm cscope.files; find . -regextype posix-extended -regex '.*[.](c|cpp|h|hpp)' >cscope.files"
    alias cs="finds; rm cscope.*out ; time cscope -R -b -q -k"
    #	-path "$PWD/arch/*" ! -path "$PWD/arch/i386*" -prune -o               \
    #	-path "$PWD/include/asm-*" ! -path "$PWD/include/asm-i386*" -prune -o \
    #	-path "$PWD/drivers*" -prune -o                                       \
    alias findk='rm cscope.files; find  $PWD                                                             \
	    -path "$PWD/tmp*" -prune -o                                           \
	    -path "$PWD/Documentation*" -prune -o                                 \
	    -path "$PWD/scripts*" -prune -o                                       \
            -name "*.[chxsS]" -print                                              \
            >cscope.files '
    alias csk="findk && rm cscope.*out ; time cscope -R -b -q -k"

## Precompiled headers
- [How to Optimize Compilation Times with Precompiled Headers (PCH Files)](https://www.codeproject.com/Articles/1188975/How-to-Optimize-Compilation-Times-with-Precompil)
- [Improving Compilation Time of C/C++ Projects](https://interrupt.memfault.com/blog/improving-compilation-times-c-cpp-projects)

# Kernel
- Read kernel module info if modinfo doesn't work:
> `strings <module> | grep vermagic`
- Serial dev [Serial-HOWTO](https://www.tldp.org/HOWTO/html_single/Serial-HOWTO)

# NW
- Find out about IB topology
> `saquery -d`
> `ibnetdiscover`
- Read LIDs on local host
> cat  /sys/class/infiniband/"rdma name"/ports/1/lid
- Other infiniband sysfs: https://www.kernel.org/doc/Documentation/ABI/stable/sysfs-class-infiniband
- Capture traffic
> `ibdump -d <rdma dev> -o d.pcap`

# ssh
Use proxy:
```bash
ssh -oHostKeyAlgorithms=+ssh-dss -J user1@proxy:port user2@host
```
```bash
scp -oHostKeyAlgorithms=+ssh-dss -J user1@proxy:port user2@host://file .
```

# mount my temperamental usb drive
```
sudo apt install ntfs-3g pmount
(a letter instead of *)
sudo ntfsfix /dev/sd*1
pmount  /dev/sd*1
```

# increase volume
```
pactl -- set-sink-volume @DEFAULT_SINK@ +10%
```
