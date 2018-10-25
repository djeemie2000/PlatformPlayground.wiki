#  Install bootloader


Good info on: https://www.techshopbd.com/uploads/product_document/STM32bluepillarduinoguide(1).pdf

_Note: installing a bootloader is not really necessary (just make sure all drivers are up to date_

* follow instructions on https://wiki.stm32duino.com/index.php?title=Burning_the_bootloader
* Download the correct bootloader binary, in this case generic_boot20_pc13.bin
  * from https://github.com/rogerclarkmelbourne/STM32duino-bootloader/tree/master/binaries 
* connect USB for power
* connect serial USB cable to GND, PA_9 to TX (yellow), Pa_10 to RX (orange)
* Set boot0 to 1 and boot1 to 0 
* power on
* start stm demo software and upload boot  
  *  download software from http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/flasher-stm32.html

# Firmware upload using ST-Link

* connect pins
* put boot0 jumper to 0 and boot1 to 0 as well
  * see TODO
* **never connect USB power and 3V3 power on ST-LINK at the same time! this will kill your blue pill**
* no need for changes in platform.ini file, default uses st-link
* in case of LIBUSB_ERROR_NOT_SUPPORTED error, update ST-Link drivers
  * https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html
  * need to enter email, then you get a download link

# Serial communication

* install up to date drivers TODO
  * ??? st.com website ??...
* in case platformio serial monitor is not working (this happens with atom on windows)
  * check baudrate in firmware vs baudrate settings
    * recommended to add line in platformio.ini: monitor_speed = 115200
  * use visual studio code instead of atom
  * try putty
    * first set serial settings (115200, com port) in serial tab
    * select Serial in main tab
  * try running arduino gui -> serial monitor


# firmware upload using dfu USB
* TODO

# hardware

* mbed pinnames:
  * https://github.com/ARMmbed/mbed-os/tree/master/targets/TARGET_STM/TARGET_STM32F1/TARGET_BLUEPILL_F103C8
* **PWM pins: PB_6, PB_7, BP_8, PB_9 cannot be used!** 
  * https://github.com/ARMmbed/mbed-os/blob/master/targets/TARGET_STM/TARGET_STM32F1/TARGET_BLUEPILL_F103C8/PeripheralPins.c
* mbed pinout : see https://os.mbed.com/users/hudakz/code/STM32F103C8T6_Hello/
  * ![mbed blue pill pinout](https://os.mbed.com/media/uploads/hudakz/stm32f103c8t6_pinout_voltage01.png)
* https://wiki.stm32duino.com/index.php?title=Blue_Pill
![blue pill pinout](https://wiki.stm32duino.com/images/thumb/a/ae/Bluepillpinout.gif/700px-Bluepillpinout.gif)
