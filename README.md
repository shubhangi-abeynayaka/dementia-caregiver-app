# OrbitCare — Dementia Caregiver Tracking Platform

**Application version:** 1.0.0

OrbitCare is a caregiver dashboard for monitoring location and status data from a patient-worn tracking device. The application combines a React web interface with a Node.js backend that receives device messages over MQTT, stores telemetry and incidents in SQLite, and streams updates to connected browsers with Socket.IO.

> **Safety notice:** OrbitCare is a prototype, not a certified medical device or emergency-response service. Do not rely on it as the sole means of monitoring a person or responding to an emergency. Validate the complete hardware, network, and software setup before any use. The tracker and receiver firmware are not included in this repository.

## What it provides

- **Live caregiver dashboard:** View the latest reported status, position, and signal information.
- **Map and safe-zone display:** Show patient coordinates and the boundary received from the tracking system on Google Maps.
- **Alert handling:** Display and sound alerts for reported boundary and SOS events, with controls to reset or dismiss an alarm.
- **History and incidents:** Review telemetry and incident records persisted by the backend.
- **Boundary management:** Receive boundary points from the device and manage the saved polygon through the app and API.
- **Demo tools:** Simulate safe-zone breach and SOS events without a physical tracker.
- **Configurable connections:** Set the backend address and adjust alert preferences in Settings.

The device firmware determines and reports location status. The backend relays and records telemetry; it does not independently determine a geofence breach from GPS coordinates.

## Architecture

```text
Patient tracker                 Receiver                  Backend
ESP32 + GPS / LoRa  ── LoRa ──> ESP32 + Wi-Fi ── MQTT ──> Node.js / Express
                                                               │
                                                               ├── SQLite
                                                               ├── REST API
                                                               └── Socket.IO
                                                                      │
                                                                      ▼
                                                            React caregiver app
                                                            Google Maps display
```

The frontend connects to the backend over HTTP and Socket.IO. The backend subscribes to device telemetry through an MQTT broker and publishes alarm commands back to the receiver. Hardware firmware and MQTT broker setup are managed separately from this repository.

## Technology

| Area | Technologies |
| --- | --- |
| Frontend | React 18, Vite 8, React Router, Tailwind CSS |
| Maps | Google Maps JavaScript API via `@react-google-maps/api` |
| Realtime communication | Socket.IO client/server |
| Backend | Node.js, Express 5, MQTT.js |
| Persistence | SQLite |
| Hardware link | LoRa between tracker and receiver; MQTT between receiver and backend |

## Requirements

- Node.js **20.19+** or **22.12+**, and npm
- An MQTT broker reachable by the backend
- A Google Maps API key with the Maps JavaScript API enabled to display maps
- Compatible tracker and receiver hardware for live hardware telemetry

Demo mode can be used without the tracker and receiver. Live hardware monitoring requires the receiver firmware to publish the message formats and MQTT topics described below.

## Local development

### 1. Configure the frontend

From the repository root, install the frontend dependencies:

```bash
npm install
```

Copy `.env.example` to `.env` and set your Google Maps API key:

```env
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

For a backend running at a non-default address, you can also set:

```env
VITE_BACKEND_URL=http://localhost:5000
```

The app otherwise tries `http://localhost:5000` and `http://localhost:5001`.

### 2. Configure the backend

Install backend dependencies:

```bash
cd server
npm install
```

Create `server/.env` with the address of your MQTT broker:

```env
MQTT_BROKER_URL=mqtt://localhost:1883
PORT=5000
```

Use the broker's actual host and port if it is not running on the same machine. The backend creates or updates its SQLite database at `server/orbitcare.db`.

### 3. Start the services

Start the backend from the `server` directory:

```bash
npm run dev
```

In a second terminal, start the frontend from the repository root:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The backend listens on port `5000` by default and tries `5001` if `5000` is already occupied. Set `PORT` in `server/.env` to choose another port.

## MQTT integration

The backend subscribes to these topics:

| Topic | Direction | Purpose |
| --- | --- | --- |
| `orbitcare/location` | Receiver → backend | Location, status, and optional signal data |
| `orbitcare/boundary` | Receiver → backend | Boundary points |
| `orbitcare/signal_ch_1` | Receiver → backend | SOS and alarm status events |

The backend publishes reset and alarm commands to `orbitcare/signal_ch_2`.

### Example location message

```json
{
  "device_id": "DEVICE-009",
  "location": [
    {
      "Status": "SAFE",
      "latitude": 6.823286138538,
      "longitude": 79.966008919125
    }
  ]
}
```

The receiver should publish boundary points in batches, for example:

```json
{
  "device_id": "DEVICE-009",
  "points": [
    { "id": 1, "latitude": 6.822114, "longitude": 79.966147 },
    { "id": 2, "latitude": 6.822890, "longitude": 79.966530 },
    { "id": 3, "latitude": 6.823150, "longitude": 79.965900 }
  ]
}
```

The backend accepts structured point objects and supported boundary array formats. Signal messages may provide a `command` or `status` of `ALARM_ON`, `ALARM_OFF`, `SOS`, or `RESET`. A caregiver reset is published on `orbitcare/signal_ch_2`; the receiver should handle it in its firmware.

## Backend API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Check backend availability |
| `GET` | `/api/history` | Retrieve telemetry history |
| `POST` | `/api/history/clear` | Set the history-cleared time |
| `GET` | `/api/incidents` | Retrieve logged incidents |
| `GET` | `/api/geofence?device_id=<id>` | Retrieve the active boundary |
| `GET` | `/api/geofence/points?device_id=<id>` | Retrieve saved boundary points |
| `POST` | `/api/geofence` | Save a boundary; body includes `boundary` as latitude/longitude pairs |
| `POST` | `/api/signal/reset` | Send a reset command to the receiver |
| `POST` | `/api/signal/alarm` | Send `ALARM_ON` or `ALARM_OFF` to the receiver |

## Available scripts

Run frontend scripts from the repository root:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create the frontend production build |
| `npm run preview` | Preview the production build locally |

Run backend scripts from `server`:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the backend with nodemon |
| `npm start` | Start the backend with Node.js |

## Data and deployment considerations

- Telemetry, incident, boundary, and application-setting records are stored in the backend's SQLite database.
- Some frontend preferences and history are also cached in browser `localStorage`.
- The backend and MQTT broker must be reachable from the machines running the application and receiver.
- Configure Google Maps keys and network access appropriately for the deployment environment.
- This project does not provide production authentication or authorization. Add appropriate access controls, secure transport, and deployment hardening before exposing it beyond a trusted development network.

## Contributing

Keep changes focused and document user-visible behavior. Before submitting frontend changes, run `npm run build` from the repository root. For backend changes, verify the backend starts with the required MQTT configuration and exercise the relevant API or message flow.
