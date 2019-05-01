# SPI note

**necessary 16MB SPI flash size** (or 8MB for some images)

NOTE: default Orange Pi Zero **onboard 2MB SPI to small**, it necessary replace to another
NOTE: default **Orange Pi R1 16MB SPI** is OK

# Boot from sd

write any image to sd card , and boot mizy from sd card 

# copy from sd to spi

login to device and run this commands in shell
+ `image_copy_sd_spi yes` - copy from sd to spi 
+ `reboot` - remove sd card before reboot

## READ MORE about SPI
+ https://github.com/hyphop/miZy/wiki/SPI-images-MMC-images
+ https://github.com/hyphop/miZy/wiki/miZy-bootable-from-SPI-flash

