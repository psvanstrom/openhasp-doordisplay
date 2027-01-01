# openhasp-doordisplay

Implementation av en dörrdisplay som visar utomhus- och inomhustemperatur, busstider och skolmat. Byggd på en WT32-SC01-display med OpenHASP (https://openhasp.com) och Home Assistant (https://www.home-assistant.io/).

<img width="444" alt="image" src="https://user-images.githubusercontent.com/5547521/208207140-2e217786-7904-44ae-a059-6b8d6ce9ed81.png">


## Sensorer
| Sensor        | Beskrivning |
| ------------- |:-----|
| sensor.outside_temperature | Skapad med [Min/Max-integrationen](https://www.home-assistant.io/integrations/min_max/) som alltid tar det lägsta värdet av mina två utomhustemperatur-sensorer. |
| sensor.outside_temperature_min | Dygnets lägsta ute-temperatur, skapad med [Daily Sensor](https://github.com/jeroenterheerdt/HADailySensor) |
| sensor.outside_temperature_max | Dygnets högsta ute-temperatur, skapad med [Daily Sensor](https://github.com/jeroenterheerdt/HADailySensor) |
| sensor.inside_temperature | Skapad med [Min/Max-integrationen](https://www.home-assistant.io/integrations/min_max/) som tar medelvärdet av ett antal inomhustemperatur-sensorer|
| sensor.inside_temperature_min | Dygnets lägsta inne-temperatur, skapad med [Daily Sensor](https://github.com/jeroenterheerdt/HADailySensor) |
| sensor.inside_temperature_max | Dygnets högsta inne-temperatur, skapad med [Daily Sensor](https://github.com/jeroenterheerdt/HADailySensor) |
| weather.hem | Aktuellt väder från [Väder-integrationen](https://www.home-assistant.io/integrations/weather/) |
| sensor.hasl_* | Två busshållplatssensorer från [HASL-integrationen](https://github.com/hasl-sensor/integration) |
| sensor.skollunch_* | Scrape-sensorer som hämtar veckans skolmat från skolmaten.se |
| sensor.sophamtning_schema | Kommande sophämtningar från Stockholm Vatten och Avfall, se [sophamtning.yaml](sophamtning.yaml) |
| binary_sensor.sophamtning_visa_paminnelse | På från kl. 18 kvällen före sophämtning tills påminnelsen har kvitterats |
| sensor.sophamtning_aktuell | Datum för hämtningen som displayen påminner om |

## Installation 
1. Installera OpenHASP i Home Assistant och på displayen (https://openhasp.com/latest/)
2. Installera Daily Sensor och HASL (se länkar ovan)
3. Ladda upp [pages.jsonl](pages.jsonl) till displayen
4. Ladda ned fonten [Oswald-Heavy](https://www.dafontfree.net/oswald-heavy/f92294.htm) och ladda upp ttf-filen till displayen.
5. Ladda upp lämpliga väderikoner till displayen som matchar namnen som [väderintegrationen använder](https://www.home-assistant.io/integrations/weather/#condition-mapping). Jag utgick från dessa [ikoner](https://www.flaticon.com/packs/weather-1050).
6. Ladda upp lämpliga övriga ikoner
7. Konfigurera Home Assistant i `configuration.yaml` med innehållet i [openhasp.yaml](openhasp.yaml)
8. Modifiera så allt passar ditt hem

## Sophämtning
Från kl. 18 kvällen före sophämtning täcks hela skärmen av en orange påminnelse som listar kärlen. Den ligger kvar tills någon trycker på skärmen, eller till midnatt på hämtningsdagen. En kvittering gäller hela hämtningen, så påminnelsen kommer inte tillbaka på morgonen.

1. Lägg [sophamtning.yaml](sophamtning.yaml) i `config/packages/` och aktivera packages i `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Lägg till `sophamtning_url` med din adress i `secrets.yaml` (exempel finns överst i filen).
3. Lägg till objekten `p0b10`, `p0b12`, `p0b13` och `p0b15` från [openhasp.yaml](openhasp.yaml) och raderna med `"page":0` och `"id":10` till `"id":15` sist i `pages.jsonl` på displayen. De måste ligga sist för att hamna ovanpå klockan och knapparna.
4. Ladda upp [sophamtning.png](sophamtning.png) till displayen.
5. Starta om Home Assistant och displayen.

## Node-RED
Jag använder Node-RED för att automatisera på- och avslag av skärmen. Mellan 07:00 och 00:30 är skärmen på, därefter slås den av. Slås larmet på så slås displayen av och slås larmet på så slås displayen på om tiden är inom tidsintervallet. Varje timme körs `antiburn`-tjänsten på displayen för att förhindra inbränning. Varje navigering från startsidan startar en timer som ändrar tillbaka till startsidan efter 180 sekunder. Node-RED-flödet finns [här](nodered-flow.json).
