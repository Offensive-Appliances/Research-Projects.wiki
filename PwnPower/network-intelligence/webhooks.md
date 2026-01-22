## Webhook Alerts

PwnPower can send real-time notifications to Discord, Slack, or any webhook-compatible service.

### Setup

1. **Enable webhooks** in settings
2. **Enter your webhook URL** (Discord, Slack, or custom endpoint)
3. **Configure filters** to control which events trigger alerts
4. **Test** the connection with the test button

### Discord Integration

For Discord webhooks, PwnPower sends rich embeds with:
- Device MAC address and vendor
- Trust score and classification
- Event type with color coding
- Timestamp

### Batched Security Alerts

Deauthentication detections are batched per scan to avoid alert spam. Instead of one alert per frame, you get a single consolidated alert showing total frames detected during the scan.

> **Tip:** Start with specific filters (home devices, tracked devices) and expand as needed. "All events" can generate many notifications in busy environments.

