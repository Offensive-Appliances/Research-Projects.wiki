## Troubleshooting

### Connection Issues

**Can't find PwnPower AP**
- Verify the device is powered (check for LED activity)
- The AP name may have been changedâ€”check your WiFi list for unfamiliar networks
- Default credentials: SSID `PwnPower`, password `password`

**Web interface won't load**
- Confirm you're connected to the PwnPower network (not your home WiFi)
- Try `https://192.168.4.1` directly (accept the self-signed certificate warning)
- Clear browser cache or use incognito/private mode
- Disable VPN if active

**pwnpower.local doesn't resolve**
- Device must be connected to your home network first
- Try the assigned IP address from your router's DHCP leases
- Some networks/devices don't support mDNS
- On Android, mDNS support varies by device

### Scanning Issues

**Scans show no results**
- Move closer to target networks
- Stop any running deauth attack (scans blocked during attacks)
- Trigger a manual scan from the UI
- Check if background scanning is enabled

**Scans take too long**
- This is normalâ€”full channel scans take 10-30 seconds
- The device briefly disconnects during scans

### Chart Issues

**Charts show "Collecting data..."**
- Charts need time to populate (6-12 hours minimum)
- Data collection starts automatically on boot
- Check the history sample count in settings

**Charts show wrong times**
- Device needs NTP sync for accurate timestamps
- Connect to a network with internet access
- Without sync, times show device uptime instead

### Capture Issues

**Handshake capture fails**
- Target network must have active clients
- Try targeting specific clients instead of broadcast
- Increase capture duration (up to 120 seconds)
- Stronger signal improves success rate

**No captures appearing**
- Check the captures list at the bottom of the WiFi Security page
- Captures only succeed if EAPOL frames are captured
- Some networks resist deauth attacks

### Firmware Issues

**OTA update fails**
- Verify the `.bin` file is built for ESP32-C3
- File must be under 1.56MB (OTA partition limit)
- Try the URL fetch method if upload fails

**Device unresponsive after update**
- Wait 30 seconds for reboot to complete
- Power cycle the device
- If stuck in boot loop, reflash via debug pads

### Authentication Issues

**Forgot password**
- No recovery optionâ€”reflash firmware to reset
- Consider noting your password somewhere safe

**Session keeps expiring**
- Sessions end on device reboot
- Re-login after power cycles

## Privacy Mode

The privacy toggle (â—‰ button in header) censors sensitive information for screenshots and demos:

- MAC addresses â†’ `XX:XX:XX:XX:XX:XX`
- SSIDs â†’ `[Hidden]`
- Vendor names â†’ `[Vendor]`
- Webhook URLs â†’ `[URL Hidden]`

Toggle off to see real data again.

