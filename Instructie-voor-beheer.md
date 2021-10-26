## Korte instructie voor beheer

### Welke devices zijn er? ###
Er zijn vijf devices. Vier van Sensemakers en er is 1 in privé eigendom.
Alle devices hebben een device_id gekregen die in het script capture_mqtt.py wordt opgegeven. Dit is een locale variabele. Deze wordt ook gebruikt in Grafana en in de pythoncode om de data uit InfluxDB op te halen. 
De volgende codes zijn in gebruik:

1. OE001 - SoundSeensor op het Marineterrein
1. OE002 - privé eigendom
1. OE003 - SoundSensor bij Rob
1. OE004 - SoundSensor bij Rob
1. OE005 - locatie Schoolstraat, Amsterdam

### Waar op te hangen ###
Nodig zijn:
- 230v voor de Raspberry
- WiFi of Ethernetkabel. We gebruiken dit zodat we ook updates aan het model kunnen doorvoeren op afstand. Eventueel scriptje op een (andere) Pi zetten om wifi signaal te testen.

Andere overwegingen locatiekeuze:
- vandalisme / baldadigheid. Sensor moet niet makkelijk bereikbaar zijn.
- Maar voor fysieke beheertaken moeten we er wel bij kunnen. 
-> denk aan balkons, op een dak, aan een paal

- niet in de buurt van airco's / HVAC => (brom-)geluid verstoort de Pi.
- niet in de buurt van lampen of andere (metalen) voorwerpen die WiFi signaal kunnen verstoren.
- niet op een stille plek (geen resultaat)

### Sensor OE001 
De 1e sensor OE001 hangt op het Marineterrein op het dak boven de portiersloge. 
Via Tom v Arman is beheer te benaderen als we het dak op moeten. 
De RPI staat in 'LCD-modus' en een 3.5 inch LCD scherm kan ingeplugd worden (Velleman VMP 400), HDMI werkt NIET. 
(Wil je dit veranderen zoek dan de instructie onder home/pi/LCD-show/instructie).
Neem mee: inbus 6 voor openen bekisting, kruiskopschroevedraaier.

### Toegant tot de Pi
Toegang tot de Pi gaat via OpenVPN. Daarna kan via SSH ingelogd worden op de Pi. Wachtwoorden bekend bij projectleden. (Michiel)

### FAQ beheer ###
- Temperatuur. De CPU-temperatuur van de Pi wordt via MQTT doorgegeven naar IoT Platform. De maximaal gemeten temperatuur is 82C (begin september 2021). Bij 85C kan de Pi problemen geven. 

Fysiek:
- SD-card end of life. Deze kaartjes zijn gemaakt voor 5 jaar, maar kan al veel eerder kapot gaan. 
- Stroomuitval. De Raspberry komt vanzelf weer online. Wel moet script capture_mqtt.py opnieuw gestart worden.
- OpenVPN. De Raspberry heeft een OpenVPN verbinding. Op dit moment nog via matanga (Gijs) maar dat wordt overgezet naar een OpenVPN via SurfSara.  






