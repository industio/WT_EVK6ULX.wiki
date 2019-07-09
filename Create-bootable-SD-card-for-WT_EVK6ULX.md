
# 1.Download prebuild files
* **For WT-SOM6ULX-Y2-D256N256- version**

   Make a working directory:  
   `mkdir do_sdcard_boot`  
   `cd do_sdcard_boot`  
   Download zImage,dtb and u-boot:  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/IMAGE/sdcard-boot/evk-nand/zImage`  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/IMAGE/sdcard-boot/evk-nand/imx6ull-14x14-evk.dtb`  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/IMAGE/sdcard-boot/evk-nand/u-boot-D256N256.imx-nand`  
   Download rootfs:  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/ROOTFS/rootfs.tar.bz2`  
   Download script:  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/SCRIPTS/mk_sdcard_update_nand.sh` 
 
* **For WT-SOM6ULX-Y2-D256E8G- version**  
 
   Download zImage,dtb and u-boot:  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/IMAGE/sdcard-boot/evk-emmc/zImage`  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/IMAGE/sdcard-boot/evk-emmc/imx6ull-14x14-evk.dtb`  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/IMAGE/sdcard-boot/evk-emmc/u-boot-D256E8G.imx-emmc`  
   Download rootfs:  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/ROOTFS/rootfs.tar.bz2`  
   Download script:  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/SCRIPTS/mk_sdcard_update_emmc.sh` 

# 2.Create bootable SD card for Nand Flash version SOM  
* **For WT-SOM6ULX-Y2-D256N256- version**  

   Run download commands on Ubuntu:  
   `sudo fdisk -l `     #check the sd card's device name  ,for example /dev/sdb  
   To ensure that the sd card is not automatically mounted to the system, first execute the following command:  
   `sudo umount /dev/sdb`  
   `sudo umount /dev/sdb1 `  
   `sudo umount /dev/sdb2 `  
   Run the script:  
   `mv u-boot-D256N256.imx-nand u-boot-imx6ull14x14evk.imx-sd`  
   `sudo ./mk_sdcard_update_nand.sh  /dev/sdb   `  
   Type y and press Enter , waiting for completion   
   If “read: Illegal option -t” error occured, please run the following command and retry:   
   `sudo bash ./mk_sdcard_update_nand.sh`   

  **Note:** 
  1. The SD card needs to use root privileges, and will delete all the contents of the SD card, so the device node      of   the SD card must not be mistaken!
  2. The FAT partition of the default SD card is only 500MB. If the content of the SD card is large, you can adjust the partition size, modify the FAT size, and modify the FAT_SIZE in the corresponding script.  

# 3.Create bootable SD card for EMMC version SOM  
* **For WT-SOM6ULX-Y2-D256N256- version**  
  
   Run download commands on Ubuntu:   
   `sudo fdisk -l `      #check the sd card's device name  ,for example /dev/sdb  
   To ensure that the sd card is not automatically mounted to the system, first execute the following command:  
   `sudo umount /dev/sdb`  
   `sudo umount /dev/sdb1 `  
   `sudo umount /dev/sdb2 `  
   Run the script:  
   `mv u-boot-D256E8G.imx-emmc u-boot-imx6ull14x14evk.imx-sd`   
   `sudo ./mk_sdcard_update_emmc.sh  /dev/sdb`  
   Type y and press Enter , waiting for completion  
   If “read: Illegal option -t” error occured, please run the following command and retry:   
   `sudo bash ./mk_sdcard_update_nand.sh`   


# 4.Boot from SD card  
   Insert the SD card into the SD card slot (J12) and short the J2 before powering on.
   
 




