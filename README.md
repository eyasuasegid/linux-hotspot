# Kali Linux Hotspot Manager

A Bash-based command-line tool for creating and managing Wi-Fi hotspots on Kali Linux. It provides an interactive menu and simple CLI commands to start, stop, restart, and configure your hotspot without manually entering NetworkManager commands every time.

---

## Features

- **Start Hotspot** — Create and activate a Wi-Fi hotspot.
- **Stop Hotspot** — Stop the active hotspot.
- **Restart Hotspot** — Restart using the saved configuration.
- **Change SSID and Password** — Update your hotspot network name and password.
- **Change Network Interfaces** — Select the internet source interface and Wi-Fi broadcasting interface.
- **Hotspot Status** — Check whether the hotspot is running.
- **Show Saved Password** — Display saved hotspot credentials after fresh Linux password authentication.
- **Persistent Configuration** — Save settings and reuse them across script executions.
- **Interactive Menu** — Manage everything through a simple terminal menu.
- **CLI Support** — Execute individual operations directly from the terminal.

---

## Requirements

Before installing, make sure your system has:

- Kali Linux (or another compatible Debian-based Linux distribution).
- Bash.
- NetworkManager (`nmcli`).
- `sudo` privileges.
- A Wi-Fi adapter that supports Access Point (AP) mode.
- `iptables` for the configured forwarding and NAT rules.

Check the required commands:

```bash
command -v bash
command -v nmcli
command -v sudo
command -v iptables
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/kali-hotspot-manager.git
```

### 2. Enter the project directory

```bash
cd kali-hotspot-manager
```

### 3. Make the script executable

```bash
chmod +x hotspot
```

### 4. Run the script

```bash
./hotspot
```

The interactive menu will appear.

### 5. Optional: Install system-wide

To run the command from any directory:

```bash
sudo cp hotspot /usr/local/bin/hotspot
sudo chmod 755 /usr/local/bin/hotspot
```

You can now run:

```bash
hotspot
```

> Run the script as your normal Linux user, not with `sudo hotspot`. The script requests elevated privileges when necessary and stores configuration in your user's home directory.

---

## Interactive Menu

When you run the script without arguments, you will see:

```text
========================================
       KALI LINUX HOTSPOT MANAGER
========================================

  1. Start Hotspot
  2. Stop Hotspot
  3. Change SSID and Password
  4. Change Network Interfaces
  5. Show Hotspot Status
  6. Show Saved Password
  7. Restart Hotspot
  8. Exit

========================================
Choose an option:
```

Select an option by entering its corresponding number.

---

## Command-Line Usage

You can also manage the hotspot directly using commands.

| Command | Description |
|---|---|
| `hotspot` | Open the interactive menu |
| `hotspot menu` | Open the interactive menu |
| `hotspot start` | Start the hotspot |
| `hotspot stop` | Stop the hotspot |
| `hotspot restart` | Restart the hotspot |
| `hotspot status` | Display hotspot status |
| `hotspot change` | Change SSID and password |
| `hotspot interface` | Change network interfaces |
| `hotspot interfaces` | Alternative interface command |
| `hotspot password` | Display saved hotspot credentials |

### Examples

Start the hotspot:

```bash
hotspot start
```

Check its status:

```bash
hotspot status
```

Change the network name and password:

```bash
hotspot change
```

Change network interfaces:

```bash
hotspot interface
```

Display saved credentials:

```bash
hotspot password
```

Restart the hotspot:

```bash
hotspot restart
```

---

## Configuration

The script uses the following default configuration:

| Setting | Default Value |
|---|---|
| SSID | `hope` |
| Password | `12345678` |
| Internet Interface (FROM) | `eth0` |
| Wi-Fi Interface (TO) | `wlan0` |

These are initial defaults. You can change them through the interactive menu or CLI.

### Network Interface Configuration

The tool uses two network interfaces:

- **FROM:** The interface that provides internet connectivity.
- **TO:** The Wi-Fi interface that broadcasts the hotspot.

For example:

```text
Internet Source (FROM): eth0
Wi-Fi Hotspot (TO):     wlan0
```

Your actual interface names may be different. The script allows you to select available interfaces.

### Persistent Configuration

The configuration is stored in:

```text
~/.config/kali-hotspot/config
```

Example:

```ini
SSID=hope
PASSWORD=12345678
ETH_IFACE=eth0
WLAN_IFACE=wlan0
```

Configuration is retained between executions, so you do not need to enter your settings every time.

The configuration directory and file are created with restricted permissions to help protect the saved password.

---

## Password Requirements

The Wi-Fi password must meet the following requirements:

- Minimum length: 8 characters.
- Maximum length: 63 characters.
- Pressing Enter without entering a new password keeps the existing saved password.
- Saved credentials require fresh Linux password authentication before they are displayed.

---

## How It Works

The script uses Linux networking utilities to manage the hotspot.

1. Reads the saved configuration.
2. Checks the selected network interfaces.
3. Uses NetworkManager (`nmcli`) to create the Wi-Fi hotspot.
4. Enables IPv4 forwarding.
5. Configures NAT and forwarding rules with `iptables`.
6. Provides commands to manage the hotspot.

---

## Troubleshooting

### 1. Wi-Fi interface not found

Check available network interfaces:

```bash
ip link show
```

Check NetworkManager devices:

```bash
nmcli device status
```

Then select the correct Wi-Fi interface using:

```bash
hotspot interface
```

### 2. Wi-Fi adapter does not support AP mode

Check whether your adapter supports Access Point mode:

```bash
iw list
```

Look for:

```text
Supported interface modes:
    * managed
    * AP
```

If `AP` is not listed, your adapter or driver may not support hotspot mode.

### 3. NetworkManager is not running

Check its status:

```bash
systemctl status NetworkManager
```

Start it if necessary:

```bash
sudo systemctl start NetworkManager
```

### 4. Permission denied

Make sure the script is executable:

```bash
chmod +x hotspot
```

Run it as your normal user. The script uses `sudo` for privileged operations.

### 5. Script does not execute correctly

Check the Bash syntax:

```bash
bash -n hotspot
```

Run it explicitly with Bash:

```bash
bash hotspot
```

Do not execute the script using `sh`, because it uses Bash-specific features.

---

## Security Notes

- The hotspot password is stored locally in the user's configuration file.
- The configuration directory and file use restricted permissions (`700` and `600`).
- Displaying the saved password requires fresh Linux password authentication.
- Use a strong Wi-Fi password rather than the default example password.
- Review your existing firewall rules before using the script, especially if you have custom NAT or forwarding configurations.
- Only use this tool on systems and networks you own or have permission to manage.

---

## Limitations

- Hotspot functionality depends on Wi-Fi adapter and driver support for AP mode.
- NetworkManager must be installed and operational.
- Network interface names differ between systems.
- Internet sharing depends on the system's network configuration and firewall rules.

---

## Technologies Used

- **Bash** — Main scripting language.
- **NetworkManager (`nmcli`)** — Wi-Fi hotspot management.
- **iptables** — Network address translation and packet forwarding.
- **Linux networking utilities** — Interface and network management.

---

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes on a compatible Linux system.
5. Submit a pull request.

---

## License

This project is open-source. Add a `LICENSE` file to the repository to specify the terms under which others may use, modify, and distribute the project.

---

## Author

**Your Name**

GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)

---

⭐ If you find this project useful, consider giving the repository a star!
