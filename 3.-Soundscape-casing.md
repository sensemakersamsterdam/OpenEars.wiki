##  On this page we will describe the physical casing of the project

[This is a link](https://www.aliexpress.com/item/one-piece-Cast-aluminum-amplifier-housing-IP68-waterproof-Sealed-box-housing-for-electronics-SZOMK-junction-box/32890622760.html?spm=a2g0s.9042311.0.0.27424c4dKIc20k) for the box we have bought as a first possible candidate for the model a. It arrived on 21-03-2019 and looks quite good. Next step will be to fit in the "model-A" contents.

In this box we should fit the [miniDSP UMIK-1 USB Measurement Calibrated Microphone](https://www.amazon.com/miniDSP-UMIK-1-Measurement-Calibrated-Microphone/dp/B00N4Q25R8/ref=pd_cp_267_1?pd_rd_w=52qQr&pf_rd_p=ef4dc990-a9ca-4945-ae0b-f8d549198ed6&pf_rd_r=7AS5A7V9AJ54NG5FEXM2&pd_rd_r=f8dd7098-4ef0-11e9-b56e-8560c7ff8286&pd_rd_wg=dvN5C&pd_rd_i=B00N4Q25R8&psc=1&refRID=7AS5A7V9AJ54NG5FEXM2) and the standard [RaspberryPi Model 3B+](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/#buy-now-modal).
Because of the high load the RPI chip needs a cooling sink.

## Casing Model A
The first prototype casing will be refered to as "Model A". This casing will be mostly a replica of the SensingClue's SERVAL sound sensor prototype unit. ([SERVAL sound sensor](https://sensingclues.org/serval-sound-sensor/) )
We need at least three holes in the casing:
1. Power cable
2. Umic Microphone  (diameter 12mm)
3. Wifi antenna
Possibly a fourth hole might be needed for pressure equalisation. (needs explanation!)

Also the casing might need to accomodate a small Lipo battery to allow to RPI to shut down properly in case of a power loss.

Some shielding between antenna, battery and cpu is needed to protect against interference.

### Cooling

The cooling of the RPi soc will be an important part of the enclosure design.
The unit has to be designed te operate in the open air in all weather conditions.
The use of a fan is very efficient but requires an open airflow to the outside.
(The noise of the fan might be a problem for the microphone but may be cancelled thru the AI program ?)

Passive cooling through a heatsink looks the way to go for now. 
We could start with a heat coupling between the soc and the aluminium housing.
However we don't know yet what this means when the unit is mounted in the full summer son!

There is a lot of information on the internet about cooling:
1. Cooling a RPi with a fan https://www.youtube.com/watch?v=5Ud-grj4Zl0
2. Different types of heatsinks https://myheatsinks.com/
3. Heatsink step by step guide  https://www.digikey.nl/en/articles/techzone/2019/jan/heat-sinks-a-step-by-step-guide








