# 📘 **CampusPark – Projektübersicht**

Willkommen im offiziellen Wiki des Projekts **CampusPark** – einem verteilten, eventbasierten IoT-System zur intelligenten Parkplatzorganisation auf dem DHBW-Campus.
Dieses Wiki dient als zentrale Dokumentationsplattform für Architektur, Umsetzung, Projektplanung, Meetings und technische Hintergründe.

---

# 🚗 **Projektidee**

CampusPark überwacht die Parkplatzsituation auf dem DHBW-Campus mithilfe von:

* **ESP32-Knoten mit Metallsensoren** (jeder Parkplatz → ein Sensor)
* **Raspberry Pi Zero** zur automatischen **Kennzeichenerkennung (ALPR)**
* einer **MQTT-basierten Message-Oriented Architecture (MOA)**
* einer Reihe unabhängiger **Publisher- und Subscriber-Services**, die Ereignisse verarbeiten, aggregieren und darauf reagieren
* Edge-Displays (Arduino) für die Anzeige freier Plätze
* Web-Visualisierung für Live-Belegung, Statistiken und Warnungen

Der Fokus liegt ausdrücklich auf **Entkopplung**, **Event-Streaming**, **IoT-Integration** sowie **automatisierter Auswertung**, nicht auf monolithischen Webanwendungen.

---

# 🎯 **Ziele**

* Automatische Erfassung von belegten/freien Parkplätzen
* Echtzeit-Belegungsübersicht für Campus-Nutzer
* Kennzeichen-basierte Einfahrtserkennung
* Regelprüfung (z. B. reservierte Plätze)
* Automatisierte Benachrichtigungen bei Verstößen
* Speicherung & Analyse historischer Daten
* Prototypische, verteilte MOA-Architektur mit klarer Service-Trennung

---

# 🧩 **Systemarchitektur – High Level**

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

# 🗂️ **Architektur- und Topic-Dokumentation**

Hier findest du die wichtigsten Dokumentationsbereiche (werden fortlaufend erweitert):

* **[[Systemarchitektur](https://chatgpt.com/c/Systemarchitektur.md)](./Systemarchitektur.md)**
* **[[MQTT Topics & Datenstrukturen](https://chatgpt.com/c/Topics.md)](./Topics.md)**
* **[[Geräte & Sensorik (ESP32, Metallsensoren)](https://chatgpt.com/c/Devices.md)](./Devices.md)**
* **[[ALPR auf Raspberry Pi Zero](https://chatgpt.com/c/ALPR-Service.md)](./ALPR-Service.md)**
* **[[Services (State, Violation, Analytics, Notification)](https://chatgpt.com/c/Services.md)](./Services.md)**
* **[[Web-Dashboard](https://chatgpt.com/c/Dashboard.md)](./Dashboard.md)**
* **[[Arduino Anzeige](https://chatgpt.com/c/ArduinoDisplay.md)](./ArduinoDisplay.md)**
* **[[Zeitreihen & Analytics (InfluxDB)](https://chatgpt.com/c/Analytics.md)](./Analytics.md)**
* **[[Setup & Installation](https://chatgpt.com/c/Setup.md)](./Setup.md)**
* **[[Projektorganisation & Aufgabenverteilung](https://chatgpt.com/c/ProjectManagement.md)](./ProjectManagement.md)**

---

# 👥 **Projektorganisation**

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

---

# 🧪 **MVP (Minimal Viable Prototype)**

Der erste lauffähige Prototyp beinhaltet:

1. 2–3 ESP32-Metallsensoren → Publizieren Rohdaten
2. MQTT-Broker mit Basistopics
3. Parking-State-Service → Publiziert Belegungsstatus
4. Web-Dashboard → Zeigt Spots als frei/belegt
5. Logging-Service → Speichert States in InfluxDB

Darauf bauen anschließend ALPR, Violation-Service, SMS-Service und Display-Node auf.
