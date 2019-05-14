some examples

## save firmware 16M from sd

```
ssh root@mizy dd if=/dev/mmcblk0 bs=8192 count=2049 > /tmp/my_firmware.$(date +%s).img
```