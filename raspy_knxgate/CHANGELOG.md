# Registro modifiche (Changelog)

## 1.5.6

- **Installazione istantanea:** Aggiunto supporto alle immagini Docker precompilate (`aarch64` e `amd64`) su GitHub Container Registry, eliminando la compilazione locale e prevenendo blocchi su Raspberry Pi 3B.
- **Avvio garantito senza seriale:** Rimossi i vincoli hardware bloccanti all'avvio; l'add-on e la Console Web ora si avviano regolarmente anche prima di abilitare la seriale GPIO (`/dev/ttyAMA0`) o collegare un adattatore USB.

## 1.5.5
- **Consolidamento release**: Adeguato a tutte le evoluzioni apportate in scsgate.

## 1.0.0
- **Prima release**: integrazione dei binari C++ `raspy_knxgate` su Home Assistant OS con gestione automatica fino a 5 tentativi di avvio e supporto broker Mosquitto MQTT.
