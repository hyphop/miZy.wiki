download miZy images from https://github.com/hyphop/miZy/releases

we have SPI and MMC image types

## SPI

write to SPI flash only

*.8M.bin - spi image 
*.16M.bin - spi image

example

```
wget https://github.com/hyphop/miZy/releases/download/mpd/orange-pi-h2-miZy-musicbox-mpd.SPI.16M.bin.gz
gzip -d *.bin.gz

master@master:/tmp$ hd orange-pi-h2-miZy-musicbox-mpd.SPI.16M.bin | head 
00000000  0e 00 00 ea 65 47 4f 4e  2e 42 54 30 dd 40 14 3b  |....eGON.BT0.@.;|
00000010  00 60 00 00 53 50 4c 01  00 00 00 00 00 00 00 00  |.`..SPL.........|
00000020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000040  16 00 00 ea 14 f0 9f e5  14 f0 9f e5 14 f0 9f e5  |................|
00000050  14 f0 9f e5 14 f0 9f e5  14 f0 9f e5 14 f0 9f e5  |................|
00000060  80 00 00 00 80 00 00 00  80 00 00 00 80 00 00 00  |................|
...
```

## MMC 

write to MMC / SD only

*.MMC.hybrid.bin - sd/mmc image

```
wget https://github.com/hyphop/miZy/releases/download/mpd/orange-pi-h2-miZy-musicbox-mpd.MMC.hybrid.16M.8192.bin.gz
gzip -d *.bin.gz

hd orange-pi-h2-miZy-musicbox-mpd.MMC.hybrid.16M.8192.bin | head -n231 | tail
00001eb0  23 23 20 68 79 70 68 6f  70 20 23 23 20 20 20 0a  |## hyphop ##   .|
00001ec0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00002000  0e 00 00 ea 65 47 4f 4e  2e 42 54 30 dd 40 14 3b  |....eGON.BT0.@.;|
00002010  00 60 00 00 53 50 4c 01  00 00 00 00 00 00 00 00  |.`..SPL.........|
00002020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00002040  16 00 00 ea 14 f0 9f e5  14 f0 9f e5 14 f0 9f e5  |................|
00002050  14 f0 9f e5 14 f0 9f e5  14 f0 9f e5 14 f0 9f e5  |................|
00002060  80 00 00 00 80 00 00 00  80 00 00 00 80 00 00 00  |................|
```
