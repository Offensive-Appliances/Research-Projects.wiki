## API Reference

All endpoints require authentication via session cookie after login. The API returns JSON responses.

### Scanning

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/scan` | GET | Trigger WiFi scan |
| `/cached-scan` | GET | Get cached scan results |
| `/scan/trigger` | POST | Trigger manual scan |
| `/scan/status` | GET | Current scan state |
| `/scan/report` | GET | Full scan report JSON |
| `/scan/timeline` | GET | Historical timeline data |
| `/scan/settings` | GET | Background scan config |
| `/scan/settings` | POST | Update scan settings |
| `/scan/clear` | POST | Clear all scan data |
| `/stations` | GET | Station scan results |
| `/security-stats` | GET | Security statistics |

### Attacks & Captures

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/attack` | POST | Start/stop deauth attack |
| `/handshake` | POST | Capture WPA handshake |
| `/captures` | GET | List captured handshakes |
| `/handshake.pcap` | GET | Download capture file |
| `/general-capture` | POST | General packet capture |

### Device Intelligence

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/intelligence` | GET | Basic intelligence data |
| `/intelligence/unified` | GET | Full intelligence dashboard |
| `/devices/list` | GET | All tracked devices |
| `/devices/update` | POST | Update device settings |
| `/devices/presence` | GET | Device presence data |
| `/history/samples` | GET | Historical chart data |

### Network Configuration

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/wifi/connect` | POST | Connect to WiFi network |
| `/wifi/disconnect` | POST | Disconnect from network |
| `/wifi/settings` | POST | Update WiFi settings |
| `/wifi/status` | GET | Connection status |
| `/ap/config` | GET | Get AP settings |
| `/ap/config` | POST | Update AP settings |
| `/home-ssids` | GET | List home SSIDs |
| `/home-ssids/add` | POST | Add home SSID |
| `/home-ssids/remove` | POST | Remove home SSID |
| `/home-ssids/refresh` | POST | Refresh home device flags |

### Webhooks

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/webhook/config` | GET | Get webhook settings |
| `/webhook/config` | POST | Update webhook settings |
| `/webhook/test` | POST | Send test webhook |

### Device Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/gpio` | POST | Set smart plug state |
| `/gpio/status` | GET | Get smart plug state |
| `/ota` | POST | Upload firmware |
| `/ota/fetch` | POST | Fetch firmware from URL |

### Authentication

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/auth/status` | GET | Check auth status |
| `/auth/login` | POST | Login with password |
| `/auth/logout` | POST | End session |
| `/auth/password` | POST | Change password |

### Setup Wizard

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/wizard/status` | GET | Wizard completion state |
| `/wizard/complete` | POST | Mark wizard complete |
| `/wizard/reset` | POST | Reset wizard state |

## Credits

- **Developer:** Deki
- **Lead + Hardware:** Peaks

> **Disclaimer:** This firmware is provided as an educational example. Use at your own risk and responsibility. There is no guarantee of support.

