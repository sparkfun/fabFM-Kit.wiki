First, make sure you have all of the parts. Review the BOM (bill of materials) [here](https://github.com/sparkfun/fabFM-Kit/wiki/BOM).

The PCB (printed circuit board/big red board) has component value labels and polarity indicators. BE CAREFUL OF POLARITY!! If you are unsure of the orientation of the component, refer to the finished board image ([high resolution](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/finished-PCB.jpg)).

![finished_small](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/finished-PCB_small.jpg)

_*Notice the limited edition 2-D hologram/silk mistake on the PCB. If you receive one of these boards, feel special, because we will be fixing it soon._

## STEP 1

The first thing we can do is start assembling the PCB. Fire up the soldering iron and have your cutters handy.

You are going to want to solder everything EXCEPT the speaker. 

Let's start with the small non-polarized capacitors. Identify the 0.1uF and 1nF capacitor, they look very similar.

![caps-unpolarized](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/caps_small.jpg)

Now find the 0.1uF and 1nF labels on the PCB and solder each capacitor into its respective location. 

![PCBcaps](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/PCB-caps_smalli.jpg)

The image above has all of the 0.1uF caps and the 1nF cap soldered. Be sure to clip the exposed leads off of each part after soldering.
 
After you have the small caps soldered, move onto the resistors. To figure out which resistors are which, use a resistor color code chart. Or refer to the [image of the finished board](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/finished-PCB.jpg). 

Next move on to the polarized capacitors. 

![negative](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/negative.jpg)

Be sure to line the negative stripe on the cap, to the negative stripe on the PCB. The value of the cap is labeled on the PCB and on the cap itself. 

![radio_module-header](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/module-header-solder_small.jpg)

Now grab the radio module board and solder the 10-pin header.

![radio_module-solder](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/module-solder_small.jpg)

Then solder the module to the main PCB. PAY ATTENTION TO THE POLARIZATION! Line the VCC and GND pins up.

![orientation](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/orientation.jpg)

There are a few other parts that are polarized. Go ahead and solder them and refer to the above picture for the orientation. From left to right: Si4703 radio module, ATmega328, LM1117 voltage regulator, and the LM386M amplifier.

Go ahead and solder the barrel jack, encoder, and potentiometer. Make sure the encoder and pot are aligned and sitting flush against the PCB. 

Here is what your board should like now. 

![finished-PCB](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/finished-PCB_small.jpg)

Here is a [larger picture](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/finished-PCB.jpg).

You might notice, there are two components that are not populated, these are the DNP-330 and the LED. If you would like to add an LED, refer to the [modification section](https://github.com/sparkfun/fabFM-Kit/wiki/Modifications). 

## STEP 2

Now we can start assembling the PCB into the enclosure. 

![enclosure-PCB](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/enclosure-PCB_small.jpg)

First, get the front side of the PCB into the front panel. Make sure you are using the correct orientation of the panel; the encoder and pot have alignment pegs. Also, you might need to bend the housing out to get the PCB to fit over the mounting holes, then push the housing over the pot and encoder.

![enclosure1](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/enclosure1_small.jpg)

Now press the top three struts into the front panel, then add the back panel. Be sure to press the struts all the way through. The fitting is supposed to be tight, be patient and wiggle the joint to get the wood all the way through. The bottom struts snap in from the underside.  

## STEP 3

Now we need to add the antenna and speaker. The 20 inch wire needs to be cut down for the radio antenna and speaker wire. Suggested lengths are 12 inches for the antenna and 4 inches each for the + and - of the speaker wire. This doesn't need to be exact, although the longer the radio antenna, the better.  

![ant](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/ant.jpg)

Strip a small amount of insulation from the 12 inch piece of wire and solder it to the pin hole on the radio module labeled ANT. 

![speaker1](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/speaker1.jpg)

Now solder the two 4 inch pieces of wire to the speaker after stripping both ends. Next, drop the speaker wires through the front hole, flip the enclosure over, then solder the speaker in place.

![speaker2](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/speaker2.jpg)

![finished1](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/finished-noclothfront_small.jpg)

## STEP 4 (optional)

For the best sound (and looks), you can cover the speaker and outside of the radio with a material of your choice. This step needs to be done before affixing the outer veneer panels. If you don't want fabric on your radio, skip this step and move on to step 5. 

**Fabric lining**

![fabfm-sf](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabfm-sf-smalli.jpg)
![fabfm-cloth](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabfm-cloth_small.jpg)

The one on the left used a SparkFun t-shirt cut from the template below, along with wood glue to get everything nice and tight. The one on the right was done without glue and using non-stretchable cloth cut from the template below.

![glue](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/veneer_glue_small.jpg)

Stretchable fabric and wood glue works the best. Be very conservative with the amount of glue, you don't need much to hold the fabric to the wood. And just a drop of glue on each strut works just fine to seal everything up. Also, notice how the fabric is stretched around each strut. The template dimensions are not exact, so the best way to cut the holes is to stretch the fabric over the strut, then get a razor knife and cut the fabric to allow the strut to punch through. This way, everything looks nice and tight. 

**Paper lining**

You can also use an old map or any type of paper, to cover the outside of the enclosure.

![paper_lining](http://fab.cba.mit.edu/classes/MIT/863.09/people/mellis/final/construction570.jpg)

**Template**

![template](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabric_template_small.jpg)

Here are the template files (jpg, svg, and pdf) for cutting fabric:
* [Large JPG](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/fabric_template.jpg)
* [Fabric Template Files](https://github.com/sparkfun/fabFM-Kit/tree/master/enclosure)

## STEP 5

![unfinished](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/fabfm/unfinished.jpg)

Here is an example without a fabric covering. 

The final step is to snap on the outside panels and knobs. Remember, the press fittings are supposed to be tight and the enclosure should snap together. If the joints are a little tight, take your time and wiggle the fittings together. The wood is very forgiving. Also, repeated dis-assembly of the wooden enclosure is not suggested, since it will loosen the joints. However, if the joints become too loose, some wood glue will sure everything up.

Now, all you need to do is power the radio and you should be able to tune to FM stations! No programming required (if you are in the US). Be sure to read the [Functionality](https://github.com/sparkfun/fabFM-Kit/wiki/Functionality) section to get all of the details on how this thing works. 

Congratulations! You should now have your very own custom FM radio!