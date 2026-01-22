# Device Management

Configure your PwnPower device settings, manage firmware updates, and control connected hardware.

## Authentication

PwnPower uses session-based authentication to protect the web interface.

### First-Time Setup

On first boot, you'll see the setup wizard. Set a password to secure your device. This password is required for all future logins.

### Login

Enter your password at the login screen. Sessions persist until you log out or the device reboots.

### Changing Your Password

Go to the **Network Connection** section and use the password change option. You'll need your current password to set a new one.


## Setup Wizard

The one-time setup wizard runs on first boot (or after a flash erase). It guides you through:

1. Setting a secure password
2. Configuring the AP name and password
3. Optionally connecting to your home network

The wizard state is stored in flash and won't appear again until you explicitly reset it or erase the device.

