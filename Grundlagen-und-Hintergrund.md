
![AhoyDTU_1](https://github.com/user-attachments/assets/eca04384-6a38-4c77-af40-983d2872955d)
![AhoyDTU_1](https://github.com/user-attachments/assets/406284cc-d950-4391-ae5e-2093149438f3)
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
