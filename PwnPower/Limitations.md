## Limitations & Important Notes

### Connection Interruptions

- **Scanning disrupts your connection** - Each scan briefly disconnects you from the PwnPower AP
- You may need to reconnect after scans complete
- This is normal ESP32 behavior when switching between AP and scanning modes


### Legal Considerations

- Deauthentication attacks are **illegal in most jurisdictions** without explicit authorization
- Only use on networks you own or have written permission to test
- This tool is provided for **educational and authorized security testing only**

### Time Synchronization

- Charts and timestamps require NTP time sync
- The device syncs automatically when connected to a home network with internet
- Without sync, timestamps show device uptime instead of real wall-clock time

### mDNS Compatibility

- `pwnpower.local` requires mDNS/Bonjour support on your network
- Works on most modern routers and devices
- If it doesn't resolve, use the device's IP address directly

### Handshake Capture

- Successful captures require active clients on the target network
- The deauth-and-capture method forces clients to re-authenticate
- Captured `.pcap` files require external tools (hashcat, aircrack-ng) for password cracking

### Device Tracking Limits

- **64 devices** can be tracked simultaneously in the active database
- When full, lowest-priority devices are automatically evicted (see Background Behavior)
- Manually tracked devices are never evicted
- Device data persists across reboots
- Clearing scan data removes **all** historical information including device tracking

### Storage Limits

- **14,400 history samples** (ring buffer)
- **512 device events** (ring buffer)
- **32 APs** per scan record
- **8 stations** per AP per scan
- Oldest data is overwritten when limits are reached

