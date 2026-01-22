## Network History

PwnPower stores up to 14,400 history samples, enabling long-term trend analysis of your RF environment.

### Available Charts

| Chart | Description |
|-------|-------------|
| **Network Activity** | AP and client counts over time |
| **Channel Congestion** | Per-channel AP density over time |
| **Clients per Network** | Top 6 SSIDs ranked by client count |

All charts respond to the selected timeframe filter, showing historical data for that period.

### Time Filters

| Filter | Use Case |
|--------|----------|
| 6 hours | Short-term troubleshooting |
| 24 hours | Daily patterns |
| 3 days | Recent activity trends |
| 7 days | Weekly patterns |
| 30 days | Monthly overview |

### Data Requirements

Charts need time to populate:
- **6-12 hours** - Basic patterns visible
- **24-48 hours** - Daily cycles clear
- **7+ days** - Weekly patterns emerge

### History Storage

Each sample captures:
- Total AP count
- Total client count
- Per-channel AP distribution (channels 1-13)
- Top 6 SSIDs by client count
- Timestamp (UTC epoch)

Storage duration depends on your scan interval:
- 2-minute interval (default): ~20 days of history
- 30-minute interval: ~300 days of history

> **Tip:** For long-term monitoring, increase your scan interval. For detailed short-term analysis, use shorter intervals.

