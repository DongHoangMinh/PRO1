# ESP32 Light Monitor

Real-time light monitoring system: an ESP32 reads a BH1750 sensor and publishes over MQTT, while a Node.js server stores the data in PostgreSQL and serves a live web dashboard.

## Architecture

```text
BH1750 --I2C--> ESP32 --MQTT--> broker.hivemq.com --> Node.js --> PostgreSQL
                                                         |
                                                         +--Socket.IO--> Web dashboard
```

## Features

- Samples illuminance every 2 seconds, with NTP time sync
- Buffers up to 400 samples on the ESP32 while MQTT is disconnected
- Dashboard with device status, live chart, history table and CSV export

## Tech stack

| Layer | Technology |
|---|---|
| Firmware | C, ESP-IDF, FreeRTOS |
| Messaging | MQTT |
| Backend | Node.js, Express, Socket.IO |
| Database | PostgreSQL |

## Wiring

| BH1750 | ESP32 |
|---|---|
| SCL | GPIO 22 |
| SDA | GPIO 21 |

## Project structure

```text
ESPtoBroker/bh1750/           ESP-IDF firmware
BrokertoWeb_DB/Web_Interface/ Server and dashboard
BrokertoWeb_DB/mqtt_data/     Fake data publisher for testing
```

## Getting started

### 1. Firmware

Set `WIFI_SSID` and `WIFI_PASS` in `main/main.c` (do not commit real credentials), then:

```bash
cd ESPtoBroker/bh1750
idf.py build flash monitor
```

### 2. Server

Create a PostgreSQL database named `iotdb` and set the `PGPASSWORD` environment variable to the password of the `postgres` user. Then:

```bash
cd BrokertoWeb_DB
npm install
npm run web
```

Open http://localhost:5500

To try it without hardware, run `node mqtt_data/mqtt.js` in a second terminal.

## MQTT

- Broker: `broker.hivemq.com:1883`
- Topic: `esp32/luxbh1750`
- Payload: `{"lux": 123.45, "time": 1767719640, "device": "esp345", "location": "Room4"}`

> This is a public broker with no authentication. Use it for testing only.
