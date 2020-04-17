# Ausfall bei der FH.

- Aktuelle Gegenstelle zum Empfang der Daten wird von der FH Koeln betrieben
- In der FH Koeln wird regelmaessig in den Ferien das Rechenzentrum ueberflutet.
- Ende von FH Funding und keine Interesse mehr, das Projekt weiterzuführen.

Daher ist es wichtige, einen  nachhaltigen Ersatz zu finden, der zentrale Datenstorage zur Verfuegung stellt.
Als Alternativen kommen in Frage: 

- OKF Server von Reinhard N, Marcel und Wolfram betreut
- HW wird von "irgendjemand" bei der OKF betreut (Ansprechpartner?)
- Kein Backup
- Reinhard und Marcel haben MQTT Server aufgesetzt
      - Zugang: openair.cologne.codefor.de  Port: 1883
      - https://glaskugelsehen.wordpress.com/2018/07/11/logbuch-server-einrichten-teil-2/
- "Server" besteht aus: MQTT -> NodeRed -> Influx Backend

Alternative: School of AI

Alternative: Stuttgart (Kontakt Reiko (?))

Alternative: Köln? -> https://digitaltag.eu/bedingungen-fuer-teilnahme-wettbewerb-preis-fuer-digitales-miteinander




- Open Air App läuft auf Marcels Infrastruktur und 
    - stellt Registrierung bereit
    - Kein Backup





MQTT ‘’Konfektionierung” Beispiel: > https://github.com/marcel12bell/openair-firmware-mg/blob/99bc917377a8f6c5b73c2ffd6c421adb944dfce3/src/broker.c#L115 Todo: Mqtt Username aus der config

# Ist Zustand:

Onboarding: Openair.cologne, mittels Marcels App (s.o)

Quelle der MQTT Credentials: aus der seed.rb (nicht im Repo) werden Sensoren (mit MQTT Username/Password) initial generiert (die Daten werden später beim MQTT Broker noch mal benötigt)

Sensor werden nach dem Login bei ‘Generierung’ eines Sensors dem User angehangen: https://github.com/marcel12bell/openair-cologne-app/blob/0e8fdf9b16d25e6d611743c3ada44f9a8e1cb2da/app/controllers/sensors_controller.rb#L9 

Ein User kann mehrere Sensoren haben.

Ein Sensor kann mehrere Locations haben. 
Locations: https://github.com/marcel12bell/openair-cologne-app/blob/0e8fdf9b16d25e6d611743c3ada44f9a8e1cb2da/db/schema.rb#L27
(street, zip, longitude, latitude, altitude, face_street, quiet_condition, direction)

## Was fehlt. 
Zeitraum, wann die Location Gültigkeit hatte… derzeit nur Vermutung (created_at)

## Übergabe App > Firmware: 

App:https://github.com/marcel12bell/openair-cologne-app/blob/0e8fdf9b16d25e6d611743c3ada44f9a8e1cb2da/app/views/sensors/edit.html.erb#L51

Firmware: 
https://github.com/OpenAirCgn/firmware/blob/c8ec510aa66a25bcb6bf3c6c739e8162a1032c19/ESP32_board/ESP32_MQTT_LED_TO_OPENAIR/ESP32_MQTT_LED_TO_OPENAIR.ino#L286

Problem: Anleitungen werden nicht von allen befolgt…. ESP bekommt die MQTT Daten nicht, da nicht auf den Link in der Anleitung geklickt wird, sondern direkt auf die IP des ESP gegangen wird (von den ‘Erfahrenen’)

Firmware -> MQTT

Datenformat: https://github.com/OpenAirCgn/firmware/blob/c8ec510aa66a25bcb6bf3c6c739e8162a1032c19/ESP32_board/ESP32_MQTT_LED_TO_OPENAIR/ESP32_MQTT_LED_TO_OPENAIR.ino#L446
https://github.com/OpenAirCgn/firmware/blob/c8ec510aa66a25bcb6bf3c6c739e8162a1032c19/ESP32_board/ESP32_MQTT_LED_TO_OPENAIR/ESP32_MQTT_LED_TO_OPENAIR.ino#L459

MQTT Connect:
https://github.com/OpenAirCgn/firmware/blob/c8ec510aa66a25bcb6bf3c6c739e8162a1032c19/ESP32_board/ESP32_MQTT_LED_TO_OPENAIR/ESP32_MQTT_LED_TO_OPENAIR.ino#L359

MQTT Send:
https://github.com/OpenAirCgn/firmware/blob/c8ec510aa66a25bcb6bf3c6c739e8162a1032c19/ESP32_board/ESP32_MQTT_LED_TO_OPENAIR/ESP32_MQTT_LED_TO_OPENAIR.ino#L448
https://github.com/OpenAirCgn/firmware/blob/c8ec510aa66a25bcb6bf3c6c739e8162a1032c19/ESP32_board/ESP32_MQTT_LED_TO_OPENAIR/ESP32_MQTT_LED_TO_OPENAIR.ino#L462

MQTT Broker hat Username/Password aller Sensoren.

NodeRED (MQTT) -> Influx
    (Kein Repo)
    Feed = Username
    {key: value} aus der Firmware werden in die Influx gespeichert


Wiki von Luftdaten.info/sensor.community: https://github.com/opendata-stuttgart/meta/wiki
API: https://github.com/opendata-stuttgart/meta/wiki/APIs
{
  "software_version": "your_version", 
  "sensordatavalues":[
    {"value_type":"P1","value":"66.04"},
    {"value_type":"P2","value":"53.32"}
  ]
}  

    



Marcel “Registrierungssoftware”
 https://github.com/marcel12bell/openair-cologne-app

Neues Backend erfordert neue Firmware
Kein OTA, keine remote Änderungen möglich
Keine Konfig Änderungen, die leicht durch Endbenutzer durch durchführbar sind.
