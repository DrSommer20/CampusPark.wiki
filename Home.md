# **CampusPark – Projektübersicht**

Willkommen im offiziellen Wiki des Projekts **CampusPark** – einem verteilten, eventbasierten IoT-System zur intelligenten Parkplatzorganisation auf dem DHBW-Campus.
Dieses Wiki dient als zentrale Dokumentationsplattform für Architektur, Umsetzung, Projektplanung, Meetings und technische Hintergründe.

---

# **Projektidee**

CampusPark überwacht die Parkplatzsituation auf dem DHBW-Campus mithilfe von:

* **ESP32-Knoten mit Metallsensoren** (jeder Parkplatz → ein Sensor)
* **Raspberry Pi Zero** zur automatischen **Kennzeichenerkennung (ALPR)**
* einer **MQTT-basierten Message-Oriented Architecture (MOA)**
* einer Reihe unabhängiger **Publisher- und Subscriber-Services**, die Ereignisse verarbeiten, aggregieren und darauf reagieren
* Edge-Displays (Arduino) für die Anzeige freier Plätze
* Web-Visualisierung für Live-Belegung, Statistiken und Warnungen
* Userverwaltung (Registrierung mit Kennzeichen, Kurs, Handynummer, Name Passwort)

Der Fokus liegt ausdrücklich auf **Entkopplung**, **Event-Streaming**, **IoT-Integration** sowie **automatisierter Auswertung**, nicht auf monolithischen Webanwendungen.

---

# **Ziele**

* Automatische Erfassung von belegten/freien Parkplätzen
* Echtzeit-Belegungsübersicht für Campus-Nutzer
* Kennzeichen-basierte Einfahrtserkennung
* Kursplanbasierte Parkplatzzuordnung (anhand geplanter Vorlesungszeit -> möglichst wenig Umparken)
* Regelprüfung (z. B. reservierte Plätze)
* Automatisierte Benachrichtigungen bei Verstößen
* Automatisierte Benachrichtigung, wenn umgeparkt werden muss
* Speicherung & Analyse historischer Daten (Belegungsanalyse etc.)
* Prototypische, verteilte MOA-Architektur mit klarer Service-Trennung

**Use Case Definition**## 
tbd
#**Use Case Diagram**## 
tbd
---

# **Systemarchitektur – High Level**

Das System folgt strikt dem Prinzip **Publisher → Broker → Subscriber**:

### **Publisher**

* ESP32-Metallsensoren (Events: „Spot A-01 = belegt/frei“)
* Raspberry Pi Zero (Events: Kennzeichen)

### **Subscriber / Services**

* Parking-State-Service (Belegungsaggregation)
* Violation-Service (Regelprüfung)
* Notification-Service (SMS)
* Logging- & Analytics-Service (InfluxDB)
* Web-Dashboard (Visualisierung)
* Arduino-Display-Node (freie Plätze Anzeige)

Der **MQTT-Broker (Mosquitto)** ist die zentrale Event-Schnittstelle, jedoch *kein* Applikationsserver.
Alle Komponenten sind voneinander vollständig entkoppelt und kommunizieren nur über Topics.

---

# **Architektur- und Topic-Dokumentation**

Hier findest du die wichtigsten Dokumentationsbereiche (werden fortlaufend erweitert):

* **[Systemarchitektur & MQTT Topics](https://github.com/DrSommer20/CampusPark/wiki/Systemarchitektur-&-MQTT-Topics)**
* **Geräte & Sensorik (ESP32, Metallsensoren)**
* **ALPR auf Raspberry Pi Zero**
* **Services (State, Violation, Analytics, Notification)**
* **Web-Dashboard**
* **Arduino Anzeige**
* **Zeitreihen & Analytics (InfluxDB)**
* **Setup & Installation**
* **Projektorganisation & Aufgabenverteilung**
---

# **Projektorganisation**

Das Projekt folgt einem agilen, iterativen Ansatz.
Im **GitHub Projects Board** werden Aufgaben, Epics & Meilensteine verwaltet.

### Rollen & Verantwortlichkeiten

* Hardware / Sensorik (ESP32 & Metallsensoren)
* Raspberry Pi Zero / ALPR
* Parking-State-Service
* Rule-/Violation-Service
* Notification-Service
* Analytics & InfluxDB
* Web-Dashboard
* Dokumentation & Präsentation

Gruppenrolle und Organisation
Möglich Rollen:
* Projektlead/Projektkoordination - Paula
* Technical Lead - Tim
* Entwicklung Visuelle Darstellung - Sebastian, Paul
* Hardware Entwicklung - Tim , Paul
* Dokumentation (User Dokumentation, Admin Doku, Use Cases) - Johanna, Paula

---

# **MVP (Minimal Viable Prototype)**

Der erste lauffähige Prototyp beinhaltet:

1. 2–3 ESP32-Metallsensoren → Publizieren Rohdaten
2. MQTT-Broker mit Basistopics
3. Parking-State-Service → Publiziert Belegungsstatus
4. Web-Dashboard → Zeigt Spots als frei/belegt
5. Logging-Service → Speichert States in InfluxDB

Darauf bauen anschließend ALPR, Violation-Service, SMS-Service und Display-Node auf.
