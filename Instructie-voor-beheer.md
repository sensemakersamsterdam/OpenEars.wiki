## Korte instructie voor beheer

### Fysiek beheer
De sensor hangt op het Marineterrein op het dak boven de portiersloge. 
Via Tom v Arman is beheer te benaderen als we het dak op moeten. 
De RPI staat in 'LCD-modus' en een 3.5 inch LCD scherm kan ingeplugd worden (Velleman VMP 400), HDMI werkt NIET. 
(Wil je dit veranderen zoek dan de instructie onder home/pi/LCD-show/instructie).
Neem mee: inbus 6 voor openen bekisting, kruiskopschroevedraaier, water

### Online beheer
Toegang tot de Pi gaat via OpenVPN (zie elders).

### FAQ beheer ###
Weer:
- De CPU-temperatuur van de Pi wordt via MQTT doorgegeven naar IoT Platform. For more information on min/max temps see [this link](https://www.raspberrypi.org/documentation/faqs/#pi-performance-temps) 
- Neerslag. De behuizing van de Pi is waterdicht (getest met tuinslang ;-)) en stevig afgetapet. 

Fysiek:
- SD-card end of life. Deze kaartjes zijn gemaakt voor 5 jaar, maar kan al veel eerder kapot gaan. 
- Stroomuitval. De Raspberry komt vanzelf weer online. Wel moet script capture_mqtt.py opnieuw gestart worden. 






