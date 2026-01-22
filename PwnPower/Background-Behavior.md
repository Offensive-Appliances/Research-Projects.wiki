## Background Behavior

PwnPower is designed to work unattended. Once powered on, it continuously monitors your environment without any interaction required.

### Autonomous Systems

The device runs four independent background systems:

1. **Background Scanner** - Scans all WiFi channels at your configured interval (default: every 2 minutes)
2. **Idle Scanner** - Activates when no one has touched the web UI:
   - Performs deeper network analysis
   - Automatically captures handshakes from WPA2 networks with active clients
3. **Device Lifecycle Tracker** - Monitors device arrivals and departures, calculates trust scores
4. **Webhook Dispatcher** - Sends Discord/Slack alerts based on your configured filters

### Idle Mode

The device tracks web interface activity. After the idle threshold (default: 60 seconds, configurable 30-600s), it enters idle mode and begins opportunistic handshake capture on networks with active clients.

## Data Storage

### Storage Partition

PwnPower has a dedicated 768KB flash partition for persistent data. All data survives reboots.

**What gets stored:**
- Scan records with full AP and client details
- Historical network activity samples for charts
- Device lifecycle events (arrivals, departures, first sightings)
- Device database with trust scores and tracking preferences

### Storage Limits

| Data Type | Limit | Notes |
|-----------|-------|-------|
| History samples | 14,400 max | Ring buffer, oldest replaced |
| Device events | 512 | Ring buffer, oldest replaced |
| Tracked devices | 64 | Smart eviction of least-important devices |
| APs per scan | 32 | Merged across scans |
| Stations per AP | 8 | Per scan record |
| SSIDs per history sample | 6 | Top networks by client count |
| Home SSIDs | 3 | Additional networks for presence tracking |

### History Duration by Scan Interval

The 14,400-sample buffer stores different time periods depending on your scan interval:

| Scan Interval | History Duration |
|---------------|------------------|
| 1 minute | ~10 days |
| 2 minutes (default) | ~20 days |
| 5 minutes | ~50 days |
| 10 minutes | ~100 days |
| 30 minutes | ~300 days |

### Smart Device Eviction

When the 64-device limit is reached, PwnPower automatically evicts the lowest-priority device based on:
- Recency (when was it last seen?)
- Sighting frequency (how often does it appear?)
- Home device status (home devices are prioritized)
- Tracked status (manually tracked devices are never evicted)

> **Tip:** Mark important devices as "tracked" to ensure they're never evicted from the database.

