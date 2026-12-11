# Raspy KNXGate

Gateway C++ per collegare il bus **KNX** a **Home Assistant** tramite broker **MQTT**.

## Funzionalità
- Supporto porte seriali GPIO (`/dev/ttyAMA0`, `/dev/ttyS0`) e adattatori USB-Seriale.
- Console Web interattiva integrata con comandi rapidi (`knx-log`, `knx-stop`, `knx-start`).
- Lettura automatica del file di configurazione `/config/knxconfig`.

## Configurazione iniziale
1. Installa e avvia l'add-on **Mosquitto broker**.
2. Nella scheda **Configurazione** di questa app, seleziona l'eseguibile, la porta seriale e inserisci le credenziali MQTT.
3. Avvia l'app e apri l'**Interfaccia Web** per generare o modificare `/config/knxconfig` tramite `knxlog` / `knxdiscover`.


