### Fabric Options

For the best sound (and looks), you can cover the speaker and outside of the radio with a material of your choice. This step needs to be done before affixing the outer veneer panels. Wood glue will hold the structure together (if need be) and hold the fabric pulled clean over. Otherwise, you can have the material friction fit between the inside panel and exterior panel, but it might not fit as tight as using glue.

![template](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabric_template_small.jpg)

Here are the template files (jpg, svg, and pdf) for cutting fabric:
* [Large JPG](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabric_template.jpg)
* [Fabric Template Files](https://github.com/sparkfun/fabFM-Kit/tree/master/enclosure)

**Fabric lining**

![fabfm-sf](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabfm-sf-smalli.jpg)
![fabfm-cloth](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabfm-cloth_small.jpg)

The one on the left used a SparkFun t-shirt cut from the template below. Wood glue was used to hold the fabric to the wood, and since I had the glue out, I went ahead and glued all of the joints. 

The one on the right was done without glue and using non-stretchable cloth cut from the template below. This one did not use glue.

![glue](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/veneer_glue_small.jpg)

Wood glue works the best. Be very conservative with the amount of glue, you don't need much to hold the fabric to the wood. And just a drop of glue on each strut works just fine to seal everything up. Also, notice how the fabric is stretched around each strut. The template dimensions are not exact, so the best way to cut the holes is to stretch the fabric over the strut, then get a razor knife and cut the fabric. This way the everything looks nice and tight. 

**Paper lining**

Use an old map or any type of paper, to cover the outside of the enclosure.

![paper_lining](http://fab.cba.mit.edu/classes/MIT/863.09/people/mellis/final/construction570.jpg)

### Programming the board in Arduino

The board runs the common STK500 serial (Arduino) bootloader, which means you can run the Arduino IDE to program your board and modify the existing code. 

ATTENTION: DO NOT use the 'Burn Bootloader' command in Arduino, since this board is using different fuse bits.

The board needs a [3.3V FTDI Basic](https://www.sparkfun.com/products/9873) to program using the serial bootloader.

First thing you will need to do is install the [Si4703 library](http://dlnmh9ip6v2uc.cloudfront.net/datasheets/BreakoutBoards/Si4703_Breakout-Arduino_1_compatible.zip). Here is a [tutorial on how to install the library](http://learn.sparkfun.com/tutorials/installing-an-arduino-library). The default fabfm source code can be found [here](https://github.com/sparkfun/fabFM-Kit/tree/master/firmware). After you have installed the Si4703 library, drop the fabfm.ino file into your main Arduino directory. 

To program in Arduino, be sure you are using at least Arduino 1.0, select 'Arduino Pro or Pro Mini (3.3V, 8MHz) w/ ATmega328', and then select your COM port.  

This board does not use an external oscillator, since we wanted to keep the BOM count down and thus *could* have large serial bit rate errors. We test all of the bootloaders on our boards, so we should be able to catch any mis-calibrated ICs, but there is a chance the error margin could be small enough to pass our test and fail with the user. However, this condition should have a very low probability of occurrence. If you have any trouble loading your code, please contact techsupport@sparkfun.com 

### Hardware Modifications

**FTDI Basic solder jumper** If you close the jumper, you can power your radio over USB (FTDI Basic). Otherwise, leave the jumper open to power off of the barrel jack. This options should only be used to make development on the board easier, since you only need one power source. For normal operating conditions, you should use an external power supply at 9V.

**Adding an LED**

On the board, there is a spot for an LED. The suggested parts are not included in the kit, but can be found here. <a href="https://www.sparkfun.com/products/533" target="_blank">LED</a> and current limiting [resistor](https://www.sparkfun.com/products/8377).

First, make sure the LED is installed in the correct direction.

Then, solder the resistor in place.

The default code should light the LED when a station is in tune. 

### Adjusting the band settings (for outside the USA). 

To adjust your radio for European frequencies, you will need to look in the Si4703_Breakout.cpp file found in the Si4703 library file. The Si4703 library files can be found [here](http://dlnmh9ip6v2uc.cloudfront.net/datasheets/BreakoutBoards/Si4703_Breakout-Arduino_1_compatible.zip).

The functions:

`void Si4703_Breakout::setChannel(int channel)`

`int Si4703_Breakout::getChannel()`

Need to have have a few lines uncommented. See the code for more details.