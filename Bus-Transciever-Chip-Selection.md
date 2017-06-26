Normal channel pricing on the MAX487 chips are significantly higher than that. The lowest listed price for a MAX chip at quantity of 1000+ is $1.63. Based on that pricing, plus the fact that there at least three different sets of markings on the chips pictured in the current ebay listings. I'd consider those chips a high probability of being counterfeit, meaning they may or may not match the specifications on the datasheet. That being said, lets talk about the reasons to select an RS-485 chip. There are four main differences between these chips power draw, data rate, bus load and price.

Data Rate
For our purposes we want the highest data rate we can sustain. We will be round robin asking boards if they have inputs so we want this as fast as possible so the latency is low between a switch being flipped and the switch acting in game. Ideally this is 250ms or less in order to "feel" right and not delayed. For DCS-BIOS which is mainly centered around an arduino echo system the majority chips (ATMEGA328P or ATMEGA32U4) can only sustain 250kbps before we start having problems keeping up. Faster can probably be attained by dropping the arduino libraries but that defeats some of the purpose of allowing folks to work in an easy environment. Some arduino compatible boards like the teensy series are able to go faster, but many of them are 3.3v not 5v. Be careful when using one of these as many of the RS-485 driver chips are 5v.

In regards to RS-485 chip selection make sure the chip you select has a high enough max rate to enable your desired speed. I prefer to have my chip rated higher than my desired speed. For me that eliminates the MAX487 chip as it's max is 250kbps, so I would move to the MAX485 or MAX1487 chips with 2.5Mbps if you want to stick witht he MAX lineup.

Bus Load
The RS-485 standard specifies a max of 32 devices on a single bus. This is not an arbitrary number that can be played with. There is a lot of math and engineering around the electrical characteristics that these drivers are designed around. That being said as technology has gotten better chip manufacturers have started designing "partial load" transceivers where they have half or quarter of the electrical load on the bus, increasing the number of devices on the bus.

For our use case we really will never have more than 32 devices on the bus. As I said above you want the latency of sending switch information at 250ms or under which means you need to poll each board 4-5 times per second. At 250kpbs you don't have enough bandwidth to send 30fps updates from DCS BIOS and poll more than a dozen or so panels. This means quarter load transmitters are not a value add for us, so don't pay more for them.

Power Draw
Chips can have radically different power draw and you need to do the math in terms of total power draw for your entire pit not just a single card. When calculating total power draw keep in mind there is only one transmitter at a time per bus, but everyone else is receiving. Calculating actual supply draw is a little more complicated, but the draw values in the table below will give you directional comparison between the chips.

Some chips have a lower power shutdown (ex: MAX481) where you can shutdown and draw even less current. Since we never have an situation where we want micro-controller on but RS-485 off the extra feature is useless to us. In addition we are usually trying to max out the number of IO lines to our inputs so we don't want to dedicate another IO pin to control power mode of the transceiver.

Chip Comparisons
Here is a quick list of chips that I found which are pin compatible when using DIP or SOIC variants. I have only included chips which have higher than 250kbps as max data rate, and eliminated variants that only have features that don't matter to us. These are all 5V chips, 3.3V variants all cost $2.80+.

**Mfr**|**Chip**|**Cost**|**Total Cost**|**Max Data Rate (Mbps)**|**Receiving (mA)**|**Transmitting (mA)**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
MAXIM|MAX485|$1.68|$84.00|2.5|0.3|0.5
MAXIM|MAX1487|$1.68|$84.00|2.4|0.23|0.3
Texas Instruments|SN75176|$0.68|$34.00|10|26|42
Texas Instruments|SN65HVD485E|$1.72|$86.00|10|1|2
Exar|SP485|$0.78|$39.00|5|0.9|0.9
Exar|SP485E|$0.78|$39.00|10|0.6|0.9
ST|ST485C|$0.76|$38.00|2.5|0.5|0.9
ST|ST485E|$0.79|$39.50|5|0.3|0.4
Intersil|ISL81487E|$1.34|$67.00|5|0.35|0.4

All pricing is for 50 chips from Digi-Key for an SOIC-8 chip, but I checked several reputable distributors and they are all pretty close. Through hole DIP versions are a little higher across the board.

The TI chip I was refering to was the SN75176, which has obviously more power draw but significantly lower cost. It had been a while since I did a comparison and I will probably use the ST485C for my panels control boards. 

[Source: Gadroc @ ED Forums](https://forums.eagle.ru/showpost.php?p=3179130&postcount=5)