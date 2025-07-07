Nach dem Aufbau eines Balkonkraftwerks interessieren sich viele Anwender*innen für deren Leistungs- und Betriebsdaten. Zum Auslesen der Daten eines Wechselrichters kann eine Datenübertragungseinheiten (DTU) des Herstellers Hoymiles verwendet werden. Diese DTU sendet alle Daten an die Cloud des Herstellers, die dann bequem via Smartphone, Tablett oder Heimcomputer abgefragt werden können.

Wer seine Daten nicht an die Hoymiles-Cloud senden möchte, kann alternativ die AhoyDTU aus dem Projekt `ahoy (lumapu)` einsetzen. Diese AhoyDTU wird von einer Interessengemeinschaft freier Softwareentwickler programmiert. Die Daten bleiben somit in der Hoheit des Betreibers, also uns selbst.

Es gibt Anwender*innen, die die AhoyDTU auf einen ESP8266 oder auf einem ESP32 installieren und mit der Präsentation der aktuellen Daten auf einem Tablett / Handy glücklich sind. Hierzu gibt es bereits genügend Informationsquellen, sie sind schon mehrfach erprobt und werden insgesamt für „sehr gut“ befunden. Diese Anwender*innen müssen jetzt nicht weiterlesen.

Andere Anwender*innen möchten eine Zeitreihendatenbank (z.B.: Volkszähler, InfluxDB, …) einsetzen und die Historie der Daten für spätere Auswertungen speichern. Hierzu eignen sich verschiedene IT Lösungen, angefangen vom Microcontroller (z.B.: einem Raspberry-Pi), der eigene PC, ein NAS Datenspeicher via Docker oder eine externe Cloud. Das nachfolgende Dokument ist für diese Gruppe von Anwender*innen gedacht.

Zum Betrieb der AhoyDTU und der notwendigen Middleware (z.B.: Volkszähler, InfluxDB, …) müssen die grundlegenden datentechnische Zusammenhänge verstanden werden, damit Aufbau, Konfiguration und Betrieb auf eine individuelle Umgebung angepasst werden kann.
Von den Lesern*innen wird erwartet, dass der Zweck der AhoyDTU, sowie der IT-Komponenten die hier als Middleware bezeichnet werden, bekannt ist. Euer eigenes Wissen, gepaart mit euren persönlichen Fähigkeiten ermächtigt euch, diese IT-Tools zu nutzen. Wer dies nicht selbst verantworten will, muss sich an Fachkräfte wenden. Das ist wie beim Autofahren, wer es nicht will oder nicht kann, fährt besser Taxi oder Bus, das ist vollkommen OK.

Wer eine AhoyDTU mit Zeitreihendatenbank aufbauen will, muss verstehen, „wie“ die einzelnen Teile (Hardware, Software, Netzwerk) miteinander kommunizieren und interagieren. Die Voraussetzungen zur Installation, Konfiguration und Betrieb der einzelnen IT-Komponenten, sowie deren Leistungsfähigkeit ist bereits vielfach dokumentiert und kann im Internet nachgelesen werden. Hier geht um die Kommunikation zwischen den einzelnen IT-Komponenten, bzw. den Tools in einer Komponente. Erst beim Betrieb in einer Docker Umgebung zeigen sich die besonderen Herausforderungen der Interprozesskommunikation (IPC), da hier jede Schnittstelle betrachtet und ggf. konfiguriert werden muss.

Der Autor arbeitet seit mehr als 40 Jahren mit IT-Systemen in den verschiedensten Rollen. Dort habe ich immer wieder erkannt, dass Menschen in unserer Welt, die unterschiedlichsten Herausforderungen haben und dafür „Hilfsmittel“ suchen. In der IT nennen wir die Menschen auch Anwender (oder User) und die Hilfsmittel nennen wir Tools, Anwendung oder Applikation. Ihr merkt schon, es geht um Kommunikation.

Wie oben beschrieben, werden für diese Aufgaben IT-basierte Werkzeuge genutzt. Jedes einzelne Werkzeug (Tool) bearbeitet in der Regel eine bestimmte Aufgabe. Erst das Zusammenwirken vieler verschiedener Tools bietet den Anwendern einen Mehrwert, und dieser Mehrwert gilt es im Auge zu behalten.

## Gruppierung der IT-Komponenten
Die einzelnen Tools werden zu IT-Komponenten gruppiert und diese Gruppen müssen miteinander kommunizieren. Das Wissen um diese Kommunikation hilft beim strukturierten Aufbau, der Installation, bei der Konfiguration und beim Betrieb. In diesem Projekt geht es um eine AhoyDTU zum Auslesen eines oder mehrer Wechselrichters der Fa. Hoymiles, der Präsentation auf einer Web-Seite und der Datenspeicherung, sowie der Auswertung in einer Volkszähler-Instanz.
Das folgende Bild zeigt die Gruppen von IT Komponenten, welche Rund um ein Balkonkraftwerk mit einem Wechselrichter der Fa. Hoymiles verwendet werden.

![AhoyDTU_1](https://github.com/user-attachments/assets/406284cc-d950-4391-ae5e-2093149438f3)

## Das Balkonkraftwerk
Der Aufbau des Balkonkraftwerks wird in diesem Dokument nicht behandelt, trotzdem einige Worte hierzu. Der Betreiber eines Balkonkraftwerks ist für den sicheren Aufbau zuständig. Dies beinhaltet nicht nur den elektrischen Anteil, hier muss vor allem auf den mechanischen Aufbau geachtet werden. An vielen Orten in Deutschland gibt es einzelne Windböen von mehr als (nur) 8 Bft. Das ein- und andere Balkongeländer ist nicht für eine dauerhafte Verkleidung (Verschalung) durch ein PV-Modul ausgelegt. 
Auf einem Flachdach lose aufgestellte PV-Module müssen beschwert werden. Hier sind min. 100 Kg für jedes einzelne PV-Modul mit 1,7 m² vorzusehen, dies wird nicht jede Gartenhütte aushalten!
Aerodynamisch sind PV-Module nicht grade ein „Göttinger Ei“. Die Zeit wird zeigen, wie viele Balkonkraft-werke Opfer des nächsten Sturms werden. Ob Versicherungen hier einspringen, auch wenn eine feste Verbindung zum Haus besteht, ist individuell zu klären.

## Die Klassische AhoyDTU auf Basis ESP8266 / ESP32
Die klassische AhoyDTU auf Basis ESP8266 / ESP32 wird wahrscheinlich von den meisten Anwendern eingesetzt. Mit Hilfe eines Standard-Web-Browsers wird über das lokale WLAN mit den ESP-Modulen kommuniziert. Nach der einmaligen Konfiguration können die momentanen Daten des Wechselrichters im lokalen LAN (WLAN) präsentiert werden. Eine Speicherung der Daten in einer Zeitreihendatenbank erfolgt nicht.
Damit die Daten außerhalb der eigenen vier Wände präsentiert werden können, sind weitere Konfigurationen (u.a. am Internet-Router) notwendig. Diese Konfigurationen sind nicht Teil dieser Beschreibung.

## Ein MQTT-Broker im Internet
Eine mögliche Lösung zur Präsentation der Daten des Wechselrichters außerhalb des eigenen WLANs, ist die Nutzung eines öffentlichen MQTT-Brokers. Hierbei werden die Daten des Wechselrichters auf einem öffentlichen MQTT-Broker (z.B.: [www.mosquitto.org](http://www.mosquitto.org/)) publiziert. Jeder Nutzer des öffentlichen MQTT-Brokers kann diese Daten einsehen.

## Die AhoyDTU auf Basis des Raspberry-Pi mit Volkszähler
Der Ausschnitt im Bild (rechts-oben) lässt bereits die Komplexität erahnen. Hier sind mehrere IT-Komponenten zu erkennen, welche miteinander kommunizieren müssen. Erst diese Kommunikation macht aus den IT Komponenten ein IT System, welche den Anwender*innen einen Mehrwert bietet.
Folgende IT Komponenten sind zu erkennen:
* Mikroprozessor (Einplatinencomputer) Raspberry-Pi mit Betriebssystem
* AhoyDTU (Python Software)
* SPI-Schnittstelle zum Radio-Modul NRF24L01+
* Web-Server auf Basis NGINX mit PHP-CGI
* Datenbank MariaDB
* PHP FastCGI-Schnittstelle (Web-Server)
* Lokaler MQTT-Broker Mosquitto (optional)
Neben der Installation der einzelnen Software-Programme (Tools) direkt auf dem Betriebssystem des Raspberry Pi, können diese Software Programme als Docker-Container installiert und konfiguriert werden. Die Installation der Software Programme als Docker-Container ist standardisiert und „out of the box“ sehr gut nutzbar. Die Konfiguration der Docker-Container erfordert jedoch umfangreiches Wissen zu den einzelnen Schnittstellen.
Vorteil: Die Docker-Container laufen in jeweils eigenen Speichersegmenten, die Speicherbereiche sind somit absolut getrennt.

## Ein Tablett bzw. Handy zur Darstellung der Auswertung
Der Volkszähler aus dem letzten Absatz, präsentiert die Daten des Balkonkraftwerks mit Hilfe eines Web-Servers. Diese Daten können mit jedem modernen Web-Browsers ausgelesen und analysiert werden.
Zur Handhabung des Volkszählers ist umfangreiches Wissen um die Daten erforderlich:
* Art der Daten (absolute oder relative Werte)
* SI-Einheit der Werte (Watt, Volt, Ampere, kWh, %, °C, …)
* Kennung der Werte (UUID)
Zur Auswertung und zur Präsentation muss die Web-Seite des Volkszählers konfiguriert werden. Die Konfiguration wird in den Cookies des Browsers gespeichert. Achtung: Werden diese Cookies beim Beenden des Browsers gelöscht, so wird auch die zuvor erstelle Konfiguration gelöscht!

## Grundlagen zur Verwendung von IT-Komponenten
IT Komponenten bestehen nicht nur aus einem Stück Hardware oder ein paar Zeilen Programmcode. Erst aus dem Zusammenspiel von Hardware, Programmcode, Schnittstellen, Datenspeichern und Konfigurationsdaten in einer definierten Arbeitsumgebung entsteht eine IT-Komponente. Mehrere IT Komponenten, welche die unterschiedlichsten Aufgaben erledigen, machen daraus ein IT System, welches den Anwender*innen einen Mehrwert bietet.
Betrachten wir nun die Einzelzeile einer IT Komponente aus Betriebssicht: 
* Environment Description: Hardware, operating system 
* Control: systemctl, user, process, environment-variables
* Interface: SPI (NRF24L01+), REST, HTTP, Socket
* Default-Config (program-code)
* File-based-Config (/etc/…)
* Temp-Data: Cache, process-pid
* Persistent Data: data-base
* Logging: access, error

![AhoyDTU_2](https://github.com/user-attachments/assets/8fce5b58-5718-4ea3-8934-7e5afb150b80)

Für jede Software Komponente (Tool) müssen wir all diese Punkte betrachten und deren Eigenschaften kennen. Beispielsweise ist es wichtig zu wissen, ob Daten als persistente Daten selbst verarbeitet werden oder über eine Schnittstelle anderen Tools zur Verfügung gestellt werden. 
Weiterhin stellt sich die Frage, woher die zu verarbeitenden Daten kommen und welche Eigenschaften sie haben. Oftmals werden diese Daten über eine Schnittstelle (z.B.: SPI) eingelesen. Für den Prozess ist es dann wichtig zu erkennen, wann neue Daten vorliegen und ab wann sie verarbeitet werden dürfen.
