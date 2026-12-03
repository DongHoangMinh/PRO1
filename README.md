# ESP32 Light Monitor

Real-time light monitoring system. An ESP32 reads a BH1750 sensor and publishes over MQTT, while a Node.js server stores the data in PostgreSQL and serves a live web dashboard.

## Contents

- [Architecture](#architecture)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Hardware](#hardware)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Data format](#data-format)
- [HTTP API](#http-api)
- [Limitations](#limitations)

## Architecture

```text
BH1750 --I2C--> ESP32 --MQTT--> broker.hivemq.com --> Node.js --> PostgreSQL
                                                         |
                                                         +--Socket.IO--> Web dashboard
```

1. The ESP32 reads illuminance from the BH1750 and timestamps each sample.
2. Samples are placed in a FreeRTOS queue, then published to an MQTT topic.
3. The server subscribes to the topic and inserts each message into PostgreSQL.
4. New readings are pushed to connected browsers through Socket.IO.

## Features

### Firmware

- Samples every 2 seconds in BH1750 continuous high-resolution mode
- Keeps readings from 0 up to (not including) 5000 lux
- Syncs time over NTP (`vn.pool.ntp.org`)
- Separate FreeRTOS tasks for sensor reading and MQTT publishing
- Queue of 400 samples to ride out MQTT disconnections (in RAM, lost on reboot)
- Publishes with QoS 1 and reconnects Wi-Fi automatically

### Dashboard

- Devices grouped by location, each with its latest value and a mini chart
- Status based on the age of the last sample: Online (under 6 s), Warning (under 12 s), Offline
- Per-device detail chart of recent readings
- History table with time-range filter, 10 rows per page
- CSV export for a selected time range

## Tech stack

| Layer | Technology |
|---|---|
| Firmware | C, ESP-IDF, FreeRTOS |
| Messaging | MQTT |
| Backend | Node.js, Express, Socket.IO |
| Database | PostgreSQL |
| Frontend | HTML, JavaScript |

## Hardware

- ESP32 development board
- BH1750 light sensor (I2C address `0x23`, bus speed 100 kHz)

| BH1750 | ESP32 |
|---|---|
| SCL | GPIO 22 |
| SDA | GPIO 21 |

Connect VCC and GND according to your sensor module.

## Project structure

```text
ESPtoBroker/bh1750/
  main/main.c            Firmware: sensor, Wi-Fi, NTP, MQTT
BrokertoWeb_DB/
  Web_Interface/main.js  Server: MQTT subscriber, database, API, Socket.IO
  Web_Interface/public/  Dashboard (index.html, logic.js, chart.js)
  mqtt_data/mqtt.js      Fake data publisher for testing
```

## Getting started

### Prerequisites

- ESP-IDF
- Node.js and npm
- PostgreSQL running on `localhost:5432`

### 1. Database

```sql
CREATE DATABASE iotdb;
```

The server creates the `bh1750lux` table and its index on startup.

| Column | Type |
|---|---|
| id | SERIAL, primary key |
| lux | REAL |
| timestamp | TIMESTAMPTZ |
| device | VARCHAR(50) |
| location | VARCHAR(50) |

Each (device, timestamp) pair is unique.

### 2. Server

Set your database credentials in the `Pool` settings in `Web_Interface/main.js` (do not commit real passwords), then:

```bash
cd BrokertoWeb_DB
npm install
npm run web
```

Open http://localhost:5500

### 3. Firmware

Set `WIFI_SSID` and `WIFI_PASS` in `main/main.c` (do not commit real credentials), then:

```bash
cd ESPtoBroker/bh1750
idf.py build flash monitor
```

### Testing without hardware

With the server running, start the fake publisher in a second terminal:

```bash
cd BrokertoWeb_DB
node mqtt_data/mqtt.js
```

It uses fixed timestamps, so the device appears Offline. Running it again against the same database sends duplicate timestamps, which the unique constraint rejects.

## Data format

- Broker: `broker.hivemq.com:1883`
- Topic: `esp32/luxbh1750`

```json
{"lux": 123.45, "time": 1767719640, "device": "esp345", "location": "Room4"}
```

`time` is a Unix timestamp in seconds.

## HTTP API

Query parameters `from` and `to` are Unix timestamps in milliseconds.

| Endpoint | Description |
|---|---|
| `GET /api/locations` | Latest reading of every device |
| `GET /api/device/:device/history` | Last 30 readings of a device |
| `GET /api/table?device=&limit=&offset=&from=&to=` | Paginated history |
| `GET /api/export?device=&from=&to=` | All readings in a range, as JSON |

## Limitations

- The public MQTT broker has no authentication or encryption here, so anyone can read or publish to the topic. Use it for testing only.
- The web server has no user authentication.
- Device name and location are hardcoded in the firmware.
