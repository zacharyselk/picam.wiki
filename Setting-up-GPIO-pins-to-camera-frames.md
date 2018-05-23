First check the version of your firmware with<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cat /sys/firmware/devicetree/base/model`<br>
next, if you are on a RPi3 you will need to go and download the dt-blob.dts from https://github.com/raspberrypi/firmware/blob/master/extra/dt-blob.dts<br>
(If you are not on a RPi3 you can skip this)<br>

The dt-blob.dts is a file that tells the kernel what pinout each defined output, such as the left and right audio, is assigned to, which is either on the board or set I2C GPIO expander (these pins start at 128)<br>

Here you will find many defined objects listed as:<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pins_3b1" &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; for the Pi 3 rev 1.0<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pins_3b2" &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for the Pi 3 rev 1.2<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pins_3bplus" &nbsp;&nbsp;for the Pi 3 Model B+ rev 1.0<br> 

So if you are using a Pi 3 B+ rev 1.2, you will be looking for "pins_3b2"<br>
When you find the definition that corresponds to your board, you will need to change two things<br>
1. Find "pin_define@CAMERA_0_LED", under it you should see type = "external". This needs to be changed to type = "internal", also under that is "number = <X>", this is what pin that the output will be set to using BCM numbering, so you can change it to any unused pin.
2. Find where all the "pin@pX" definitions are and add "pin@pX { function = "output";  termination = "no_pulling"; }; where X is the pin that was used in the last step<br>

Finally, you need to compile this file to binary, to do run:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo dtc -I dts -O dtb -o /boot/dt-blob.bin dt-blob.dts`<br>
then, go to `/boot/config.txt` and add "disable_camera_led=3"<br>

Now whenever that camera is on, the designated pin will become active