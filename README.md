# degarden

Backend for a distributed garden-sensor network, built at Solana Colosseum (May 2025). ESP32 sensors report soil moisture and irrigation flow; this service stores the readings in TimescaleDB and serves them to the web app.

- Ingests the moisture and flow readings that the devices post
- Serves the readings for each sensor
- Estimates soil moisture at any location as a distance-weighted average of nearby sensors' hourly means (PostGIS)
- Reads sensor metadata from the project's Solana program over RPC

Rust, axum, tokio-postgres, TimescaleDB, PostGIS.

Firmware: [ESP32-Moisture](https://github.com/JohnRussell13/ESP32-Moisture), [ESP32-Flowmeter](https://github.com/JohnRussell13/ESP32-Flowmeter) (Rust on ESP32-C6).

## Run

```
cp .env.example .env   # database and Solana RPC settings
cargo run              # listens on port 3000
```

Hardware, firmware and this backend: Aleksandar Grahovac. Solana program and frontend: [Ivan Radmilovic](https://github.com/ivanrad10).
