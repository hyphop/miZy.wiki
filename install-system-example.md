# Download system

```
source=https://github.com/hyphop/miZy/releases/download/mini-turbo
name=orange_pi_zero_miZy-mini-turbo.MMC.hybrid.8M.8192.bin

# download & unpack
curl -# -k -L $source/$name.gz | gzip -dc > /tmp/$name 
# check
curl -s -k -L $source/files.md5sum | grep $name | md5sum -c
# write 
dd of=/dev/mmcblk0 < /tmp/$name
# ok system is ready to start
# boot from sd
```


