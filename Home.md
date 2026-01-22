# PwnPower

A compact WiFi security auditing tool built on ESP32-C3. Connect to the `PwnPower` access point and access the web interface at `https://pwnpower.local`.

## Quick Start

1. Power on the device
2. Connect to WiFi: `PwnPower` (password: `password`)
3. Open browser: `https://pwnpower.local`
4. Complete the one-time setup wizard

## Core Features

- **Network Scanning** - Discover nearby WiFi networks and connected clients
- **Security Testing** - Deauthentication attacks and WPA handshake capture
- **Device Tracking** - Monitor device presence with automatic trust scoring
- **Webhook Alerts** - Discord/Slack notifications for device events
- **Background Operation** - Continuous autonomous scanning and tracking
- **Smart Plug Control** - GPIO-based relay control for hardware integration

## How It Works

PwnPower runs as a WiFi access point you connect to directly. Once connected, the web interface gives you full control over scanning, attacks, and monitoring. The device operates autonomously in the backgroundâ€”scanning networks, tracking devices, and sending alertsâ€”even when you're not using the interface.

When connected to your home network, access PwnPower from any device via `https://pwnpower.local`.

