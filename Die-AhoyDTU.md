Die AhoyDTU besteht aus den Teilen:
1. a) dem Image zur Installation auf einem ESP8266 / ESP32 oder
2. b) Python Software für Raspberry-Pi
3. der SPI-Schnittstelle zum Anschluss des Radio-Moduls „NRF24L01+“
4. ggf. der Schnittstelle zum MQTT-Broker

Je nachdem, ob die AhoyDTU auf einem ESP8266 / ESP32 oder einem Raspberry-Pi installiert wird, sind die folgenden zusätzlichen Komponenten zu finden:  
a. ESP8266 / ESP32:
* Persistenter Speicher der Konfigurationsdaten
* Web-Server zur Konfiguration und zur Präsentation der aktuellen Betriebsdaten

b. Raspberry-Pi:
* Datei-basierte Konfiguration
* Log-Dateien
* REST Schnittstelle zu Zeitreihendatenbanken (Volkszähler, InfluxDB)
* NEU: Web-Server zur Konfiguration und zur Präsentation der aktuellen Betriebsdaten

<img width="678" height="173" alt="grafik" src="https://github.com/user-attachments/assets/5ee77a9f-b878-4152-b39b-e99996789b0b" />

Zusätzlich gibt es ein Interface zur Ermittlung der aktuellen Uhrzeit via NTP, dieses Interface wird im Fol-genden nicht näher betrachtet.

## Image zur Installation auf einem ESP8266 / ESP32
Die AhoyDTU Software wurde in C++ programmiert und als Image zur Installation auf einem ESP8266 bzw. den ESP32 kompiliert. Diese Images stehen zum Download bereit, inhaltlich bestehen sie aus den Komponenten:
* WLAN-Schnittstelle (wird über die Hardware bereitgestellt)
* Web-Server zur Präsentation der Daten und zur Konfiguration durch die Anwender
* SPI-Schnittstelle via GPIO-PINs zum Radio-Modul NRF24L01+
* Kommunikation mit dem Radio-Modul (Senden, Empfangen, Auswerten)
* Persistenter Speicher für Konfigurationsdaten
* Schnittstelle zum MQTT-Broker
* Schnittstelle zu NTP zum Holen der aktuellen Uhrzeit
In diesem Dokument konzentrieren wir uns auf die Installation der AhoyDTU auf einem Raspberry-Pi.  
Die Installation und der Betrieb auf einem ESP-Microcontroller sind im Internet nachzulesen, hier verzichten wir auf eine weitere Beschreibung.

## Die AhoyDTU für den Raspberry-Pi
Der Kern der AhoyDTU Software für den Raspberry-Pi wurde in der Programmiersprache Python erstellt und steht bei github (https://github.com/lumapu/ahoy) zum Download bereit. Diese AhoyDTU kann mit Hoymiles Wechselrichter kommunizieren, jedoch fehlt die Möglichkeit zur direkten Präsentation der Daten in einem Browser. Bisher wurde zur Präsentation der Daten nur ein MQTT-Broker, eine Volkszähler-Instanz oder InfluxDB verwendet.  
Im Jahre 2025 wurde die AhoyDTU für den Raspberry-Pi mit dem WebServer „nginx“ erweitert, so dass die aktuellen Daten direkt im WebServer präsentiert werden können. Diese Erweiterung basiert auf den original html-Dateien für ESP8266/ESP32. Mit Hilfe von PHP, PHP-FPM und Unix-Shell-Scripten werden die aktuellen Betriebsdaten der Wechselrichter zur Präsentation bereitgestellt. Für Anwender macht es nun keinen Unterschied, ob die AhoyDTU auf einem Raspberry-Pi oder einem ESP-Prozessor installiert ist, die optische Darstellung sollte identisch sein. Lediglich bei der Konfiguration der AhoyDTU sind spezifische Kenntnisse des Raspberry-Pi notwendig. Der Vorteil zur Nutzung des Raspberry-Pi liegt in der dauerhaften Speicherung aller Daten in einer Zeitreihendatenbank und der Möglichkeit zur Auswertung historischer Daten mit Hilfe der Volkszähler-Instanz.
Diese erweitere AhoyDTU für den Raspberry-Pi steht unter github (https://github.com/PaeserBastelstube/AhoyDTU4RPi) zum Download bereit.

### Grundlagen
Bevor wir uns nun der Installation der AhoyDTU zuwenden, muss das Betriebssystem des Raspberry-Pi eingerichtet und aktualisiert werden. Weiterhin ist der Zugriff über das Netzwerk einzurichten, damit Web-Clients die Daten auf ihrem Browser lesen können. Dieser Teil der Konfiguration ist in einem anderen Do-kument beschrieben.
Zum Betrieb der AhoyDTU gehen wir davon aus, dass das Verzeichnis „/tmp“ von allen Benutzern und allen (Hintergrund-) Prozessen verwendet werden kann:
* Die Prozesse der „AhoyDTU“ schreiben temporäre Daten ins Verzeichnis „/tmp“.
Achtung: Bei einem Reboot werden diese Daten gelöscht.
* Der WebServer liest die temporären Daten und präsentiert diese auf einer Web-Seite

Die Python Programme der AhoyDTU-Kernkomponente benötigen zusätzliche Programmbibliotheken und eine spezifische Python Umgebung. Nach der Herstellung der Python-Umgebung, müssen die Python Bibliotheken in diese „Umgebung“ installiert werden. Dieser Zusammengang (Umgebung <--> Bibliothek) stellt bei der Installation eine größere Herausforderung dar, hier bitte sorgfältig vorgehen!
Inhaltlich besteht die Kernkomponente der AhoyDTU aus den folgenden Komponenten:
* Einlesen einer dateibasierten Konfiguration
* Ausgabe in eine Log-Datei
* Kommunikation mit dem Radio-Modul (Senden, Empfangen, Auswerten)
* Ggf. Schnittstelle zum MQTT-Broker
* Ggf. Schnittstelle zu Volkszähler
* Ggf. Schnittstelle zu Influx2DB
* Ggf. Lesen von einem Energie-Meter (Stromzähler)
Die Schnittstelle und die Kommunikation mit dem Radio-Modul werden erst einmal als gegeben hingenommen, da sie keinen direkten Einfluss auf die Konfiguration und den Betrieb der hier beschriebenen IT-Komponenten haben.

## Vorbereitung des Betriebssystems
Wir beginnen mit der Aktualisierung des Betriebssystems:
```code
sudo apt-get update
sudo apt-get upgrade -y
```

### Installation zusätzlicher Komponenten im Betriebssystem
Zum Betrieb der Kernkomponente der AhoyDTU auf einem Raspberry-Pi werden zusätzliche Komponenten im Betriebssystem benötigt. Diese werden zunächst installiert:
```code
sudo apt install cmake git python3-dev libboost-python-dev python3-pip python3-rpi.gpio php-yaml nginx php-fpm
```
Zur Prüfung, ob diese Komponenten installiert wurden, ist der folgende Befehl hilfreich:
```code
dpkg -l | grep <Komponente>
```

### Aktivieren der SPI-Schnittstelle
Zur Kommunikation des Raspberry-Pi mit dem Hoymiles Wechselricher ist das Radio-Modul „nrf24L01+“ notwendig. Dieses Radio-Modul über die SPI-Schnittstelle verbunden, sie muss zuerst im Betriebssystem aktiviert werden. 
```code
sudo raspi-config
	3 Interface Options
	I3 SPI
	Select YES (use TAB Key)
```
Wir prüfen die SPI-Schnittstellen über ihre Kommunikationsdateien. Dies Ausgabe des „ls“ Befehls sollte so ähnlich aussehen:
```code
$ ls -al /dev/spi*
crw-rw---- 1 root spi 153, 0 Aug 20 14:43 /dev/spidev0.0
crw-rw---- 1 root spi 153, 1 Aug 20 14:43 /dev/spidev0.1
```

### Download und Installation der AhoyDTU Software
Zur Verhinderung ungewollter Datenzugriffe, dürfen WebServer nicht auf das HOME-Verzeichnis eines Be-nutzers (z.B.: /home/pi) zugreifen. Diese Security-Einstellung sollte auf keinen Fall deaktiviert werden, daher wird die AhoyDTU Instanz (incl. Volkswähler) außerhalb eines Benutzer-HOME-Verzeichnisses installiert. Wir empfehlen die Installation im Verzeichnis `/home/AhoyDTU`:
```code
cd /home
sudo mkdir AhoyDTU
sudo chown pi:pi AhoyDTU/
```
Anschließend wird die AhoyDTU Software von github geladen und im vorgegebenen Verzeichnis abgelegt:
```code
git clone https://github.com/PaeserBastelstube/AhoyDTU4RPi.git /home/AhoyDTU
```

## Konfiguration der AhoyDTU
Bisher wurde die AhoyDTU über die Datei `ahoy/tools/rpi/ahoy.yml` konfiguriert.  
In der aktuell vorliegenden Version der AhoyDTU wird die Konfiguration über den WebServer durchgeführt. Das zuständige Programmmodul speichert die Konfiguration in der Datei:
```code
/home/AhoyDTU/ahoy/AhoyDTU.yml
```

### Einrichten einer virtuellen Python Umgebung
Das Betriebssystem des Raspberry-Pi „Debian 12“ folgt der Empfehlung von `[PEP 668]` (https://peps.python.org/pep-0668/),
hier wurden die Python-Tools als „extern verwaltete Umgebung“ eingestuft!  
Dies bedeutet, dass die Python-Bibliotheken nicht mehr zentral im Betriebssystem verwaltet und aktualisiert werden können, sie müssen in einer virtuellen Python-Umgebung installiert und dort vom lokalen Administrator aktualisiert werden.  
Siehe: `https://docs.python.org/3/library/venv.html`

Eine virtuellen Python Umgebung hat einen privaten Charakter, sie wird nicht vom System-Administrator verwaltet.
Siehe auch: `https://www.physik.fu-berlin.de/service/it/faq/Linux-_-HPC/pep668.html`

Einrichten der virtuellen Python-Umgebung:
```code
cd /home/AhoyDTU
python3 -m venv ahoyenv
```
Weiterhin sind die folgenden Python-Module zu installieren, bzw. zu aktualisieren:
```code
ahoyenv/bin/python3 -m pip install --upgrade paho-mqtt crcmod requests pyRF24 ruamel-yaml SunTimes datetime
```

### Starten und Testen der AhoyDTU auf dem Raspberry-Pi
Zum Test der AhoyDTU können die Python Programme manuell gestartet werden:
```code
cd /home/AhoyDTU/ahoy
/home/AhoyDTU/ahoyenv/bin/python3 -um hoymiles --log-transactions --verbose --config ahoy.yml
```
Die AhoyDTU-Python Programme geben nur minimale initiale Daten auf der Konsole aus. Zur Ermittlung von Laufzeitfehlern ist die Log-Datei /tmp/AhoyDTU_<DTU-Name>.log zu analysieren. Empfehlenswert ist der folgende Lesebefehl als Hintergrund-Prozess:
```code
tail -f /tmp/AhoyDTU_<DTU-Name>.log &
```
Nach der Behebung aller Fehler ist der Start über einen Systemprozess sinnvoll.
Die notwendigen Templates sind vorbereitet und werden bei der Konfiguration über die Web-Oberfläche verwendet!

### Einbinden der AhoyDTU-Konfiguration in den NGINX-WebServer-Dienst
Zum Anzeigen der Betriebsdaten der Hoymiles Wechselrichter mit Hilfe der AhoyDTU müssen die vorvorbereiteten Konfigurationen im Betriebssystem eingebunden werden.

| File Path |  description |
| --------- |  ----------- |
|/home/AhoyDTU/etc/nginx/AhoyDTU        | für den NGINX-WebServer-Dienst |
|/home/AhoyDTU/etc/php-fpm/AhoyDTU.conf | für den PHP-FastCGI-Dienst     |

Vor der Einbindung der WebServer-Konfiguration muss die vorhandene „default-Configuration“ entfernt werden.
Die folgenden Schritte sind hierbei hilfreich, ggf. müssen die Pfade angepasst werden.
```code
sudo rm /etc/nginx/sites-enabled/default
cd /home/AhoyDTU
sudo ln -fs $(pwd)/etc/php-fpm/AhoyDTU.conf /etc/php/8.2/fpm/pool.d/AhoyDTU.conf
sudo ln -fs $(pwd)/etc/nginx/AhoyDTU /etc/nginx/sites-enabled/AhoyDTU
```

### Test und Neustart der NGINX WebServer Konfiguration
Nach dem Einbinden der Konfiguration muss die NGINX-Konfiguration getestet werden.
```code
sudo nginx -t
```

Falls keine Fehler vorliegen muss der NGINX-Systemdienst neu gestartet werden:
```code
sudo systemctl restart nginx
```
Nach dem erfolgreichen Test und Neustart des NGINX WebServers wird die AhoyDTU über einen Browser aufgerufen.
```code
http://rpi-2b.fritz.box/
```

### Fehlersuche
Falls wider Erwarten doch einen Fehler in der Konfiguration vermutet wird, hilft ein Blick in die LOG-Dateien:
```code
tail /var/log/nginx/access.log /var/log/nginx/error.log
```

