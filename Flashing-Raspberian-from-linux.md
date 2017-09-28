Flashing from linux
```bash
sudo apt-get install gddrescue
```
Unpack img

`unxz filename.img.xz` if .xz file

`unzip 2017-08-16-raspbian-stretch-lite.zip`


lsblk to find device
In my case it's `mmcblk0`
```bash
sudo ddrescue -d -D --force 2017-08-16-raspbian-stretch-lite.img /dev/mmcblk0
```