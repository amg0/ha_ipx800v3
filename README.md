# My IPX800 V3

[![GitHub Release][releases-shield]][releases]
[![GitHub Activity][commits-shield]][commits]
[![License][license-shield]](LICENSE)

![Project Maintenance][maintenance-shield]

[![BuyMeCoffee][buymecoffeebadge]][buymecoffee]

 <!--
Uncomment and customize these badges if you want to use them:
[![Discord][discord-shield]][discord]
-->

**✨ Develop in the cloud:** Want to contribute or customize this integration? Open it directly in GitHub Codespaces - no local setup required!!

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/amg0/ha_ipx800v3?quickstart=1)

![Integration_Image](img/Integration.png)

## ✨ Features

- **Easy Setup**: Simple configuration through the UI - no YAML required
- **Configuration**: hostname, port, refresh rate, options: name import, user/password
- **Optimized Polling**: only one API call for all entities/sensors and configurable refresh rate
- **Push mode**: if option requested, it will automatically configure the PUSH url on the IPX. otherwise a manual copy/paste is requested. with Push mode, the IPX will push changes into Home assistant for near real time updates
- **Diagnostic Info**: returns some device statistics
- **Reconfigurable**: Change option like the choice to import I/O names from the IPX.
- **Options Flow**: Adjust polling settings like update interval after setup
- **Custom Services**: "Reload data": force a refresh; "toggle_input": change a relay state or simulate a change on a digital input contact; "set_counter_value" & "adjust_counter_value": manage your pulse counters.
- **Custom Lovelace Card**: with editor form support and auto registration installation of the javascript module.
- **Analog Sensor calculation**: depending on the type of sensor configured on the IPX, the raw value is translated to its meaningful value by the same calculation that IPX is itself using in its Web App.
- Localization for EN 🇬🇧 and FR 🇫🇷.

**This integration will set up the following platforms:**

| Platform        | Description                     |
| --------------- | ------------------------------- |
| `sensor`        | Analog Sensor, Counter          |
| `binary_sensor` | Digital Input, API connectivity |
| `switch`        | Output Relays                   |

## ✨ Caveats

- I fully leveraging the excellent integration template from: <https://github.com/jpawlowski/hacs.integration_blueprint> so many thanks to him.

- This is a work in progress, use at your own risk and please accept evolutions.

- HACS integration is not official yet. Just use this repository directly into Home Assistant as a custom repo.

- **for developers**: if you test and develop under DevContainer/Docker, the webhook url displayed is not correct. you will need to replace the IP_ADDRESS by the ip address of your computer instead of the internal docker ip address. this issue is only when using devcontainer. also you will likely need to edit your devcontainer.json to force the port exposure by docker so that the IPX800 can call it. forwardPorts is not enough, runArgs is needed to force docker to map the ports

```json
  "runArgs": ["-p", "8123:8123"],
  "forwardPorts": [8123],
```

Not Yet Implemented Features:

- **HACS**: HACS integration not made yet but it can be installed in HA as a **custom repository link**

## 🚀 Quick Start

### Step 1: Install the Integration

**Prerequisites:** Home Assistant 2026.11 or newer (with the built-in Marketplace). An installation made through HACS earlier carries over to the Marketplace on its own.

Click the button below to open this repository in the Marketplace:

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=amg0&repository=ha_ipx800v3&category=integration)

Or add it manually in **Settings** → **Marketplace** as a custom repository: `https://github.com/amg0/ha_ipx800v3` (category: **Integration**).

Then:

1. Click "Download" to install the integration
2. **Restart Home Assistant** (if prompted after installation)

> [!NOTE]
> The My Home Assistant redirect will first take you to a landing page. Click the button there to open your Home Assistant instance.

<details>
<summary><strong>Manual Installation (Advanced)</strong></summary>

If you prefer not to use the Marketplace:

1. Download the `custom_components/my_ipx800v3/` folder from this repository
2. Copy it to your Home Assistant's `custom_components/` directory
3. Restart Home Assistant

</details>

### Step 2: Add and Configure the Integration

**Important:** You must have installed the integration first (see Step 1) and restarted Home Assistant!

#### Option 1: One-Click Setup (Quick)

Click the button below to open the configuration dialog:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=my_ipx800v3)

Follow the setup wizard:

> [!TIP]
> if you do not use the option to automatically setup the PUSH url on the IPX, you can look at the webhook url at the top of the parameter dialog box, copy it and go to your IPX Push settings page to configure ip_addr, the port and the webhook path on your IPX800 board.
> first, save the ip_add and port, then save the API path for the webhook.

> [!TIP]
> this PUSH api configuration is optional but is recommended for near real time updates. it is preferable to have a not so frequent polling interval and push option configured.

In the config dialog:

1. Enter your ipx board hostname or ip address
2. Enter your port ( 80 by default )
3. Chose if you want to import the names from the IPX board or accept default names
4. Chose if you want to automatically configure the PUSH settings on the IPX board
5. if your IPX is configured with a user/pwd security, enter a user name and a password
6. Click Submit
7. You will be moved to another dialog to enter the polling interval in seconds
8. Click Submit
9. if the API is tested successfully, Home Assistant will accept it and propose you to associate the new device with an Area

That's it! The integration will start loading your data.

> [!TIP]
> **Import Names:** when set, the integration reads and reuse the names configured on the IPX800 board.

#### Option 2: Manual Configuration

1. Go to **Settings** → **Devices & Services**
2. Click **"+ Add Integration"**
3. Search for "My IPX800 V3"
4. Follow the same setup steps as Option 1

### Step 3: Adjust Settings (Optional)

After setup, you can adjust options:

1. Go to **Settings** → **Devices & Services**
2. Find **My IPX800 V3**
3. Click **Configure** to adjust:
   - Update interval (how often to refresh data)
   - it is recommended not to overload the IPX with too frequent update and instead use the push mode to have near real time updates

You can use the **Reconfigure** command your board to chose to change the import name options ( it will impact your entities names but not the ID )

#### Configuration Options

##### During Setup

| Name           | Required | Description                                                             |
| -------------- | -------- | ----------------------------------------------------------------------- |
| Host           | Yes      | hostname or IP address                                                  |
| Port           | Yes      | IPX board port number - defaults to 80                                  |
| Import Names   | Yes      | if ON, it will import the names from the IPX to create the entity names |
| Automatic PUSH | Yes      | if ON, automatically configures the PUSH webhook on the IPX board       |
| Username       | No       | Your account username                                                   |
| Password       | No       | Your account password                                                   |

##### After Setup (Options)

You can change these anytime by clicking the **Configure** gear box on the board device:

| Name            | Default | Description               |
| --------------- | ------- | ------------------------- |
| Update Interval | 60 s    | How often to refresh data |

### Step 4: Start Using!

The integration creates several entities for your IPX800 V3 board

- **Sensors**: Analog sensors, Counter
- **Binary Sensors**: Digital Inputs, API connectivity sensor
- **Switches**: Output relays

Find all entities in **Settings** → **Devices & Services** → **My IPX800 V3** → click on the device.

## ⚒️ Available Entities

### 🌡️ Sensors

- **Analog**: a sensor per each analog ('analog') input and per each counter ('count') of the IPX. The type of analog sensor is retrieved directly from the IPX configuration on the IPX board and the sensor value calculation from the raw data is made according to the same calculation that the IPX board does itself.
  - Analog
  - Volt
  - TC4012 Sensor
  - SHT-X3:Light-LS100
  - SHT-X3:Temp-TC5050
  - SHT-X3:RH-SH100
  - TC100 Sensor
  - X400 CT10A
  - X400 CT20A
  - X400 CT50A
  - X400 CT100A
  - X200 pH Probe
  - X200 ORP Probe

### 🚦 Binary Sensors

- **Digital Input**: one sensor per each digital input ('btn'). Reflects the states of digital inputs on the board.

- **API health sensor**: tells if the connection to the IPX is established

### 🎚️ Switches

- **Output Relays**: a switch sensor per each output relays ('led') on the IPX. it reflects and enable to control (on/off) the states on the board

### ⚙ Entities Attribute

Entities have special attributes to keep some interesting information handy for scripting

- **ipx_key** : the unique key on the IPX board ( led0, btn3, count0, analog2 ... )

## 🎨 Lovelace Custom Dashboard Card

This integration includes a dedicated, high-density Lovelace Custom Card designed specifically for the IPX800 V3. It presents a compact overview of all relays, digital inputs, analog inputs, and counters associated with your board.

![Integration_Image](img/customcard.png)

### Features

- **Auto-Discovery**: Automatically finds and groups all entities (switches, binary sensors, analogs, and counters) belonging to the IPX800 V3 integration.
- **Compact Relays Grid**: Displays output relays in a dense grid with toggle controls and active state highlighting.
- **Digital Inputs LED indicators**: Shows digital inputs as passive LED dots (green/yellow when active, grey when inactive).
- **Analog Sensors**: Visualizes temperature, lux, humidity, pH, current, and voltage with matching icons and values.
- **Counter Adjustments**: Shows pulse counters with step buttons (`-10`, `-1`, `+1`, `+10`) targeting the integration's custom services directly.

### Installation & Registration

- **Automatic**: The integration registers the Lovelace Card automatically at Home Assistant startup. No manual actions are required for storage-controlled dashboards!
- **Manual (YAML or if auto-registration fails)**:
  1. Go to **Settings** → **Dashboards**
  2. Click the three dots (top right) → **Resources**
  3. Click **"+ Add Resource"**
  4. Set the URL to `/my_ipx800v3/ipx800v3-card.js` and Resource type to `JavaScript Module`.
  5. Click **Create** and refresh your browser.

### Card Configuration Options

| Option           | Type          | Default       | Description                                                                     |
| ---------------- | ------------- | ------------- | ------------------------------------------------------------------------------- |
| `type`           | string        | **Required**  | Must be `custom:ipx800v3-card`                                                  |
| `title`          | string        | _Device Name_ | Custom title at the top of the card                                             |
| `device_filter`  | string / list | _None_        | Substring filter (comma-separated or list) to match entity IDs with OR matching |
| `device_exclude` | string / list | _None_        | Substring filter (comma-separated or list) to exclude matching entity IDs       |
| `relay_columns`  | integer       | `4`           | Number of columns for the Relay grid (e.g. 4 or 8)                              |
| `input_columns`  | integer       | `4`           | Number of columns for the Digital Inputs grid                                   |
| `analog_columns` | integer       | `2`           | Number of columns for the Analog Inputs grid                                    |

### Basic Card Example

Add this card to your dashboard using the Code Editor:

```yaml
type: custom:ipx800v3-card
title: Ground Floor IPX800
device_filter: my_ipx800v3
device_exclude: Relay, Input, Analog, Counter
relay_columns: 4
input_columns: 4
```

## Custom Actions

The integration provides services for advanced automation:

### `my_ipx800v3.reload_data`

Manually refresh data from the API without waiting for the update interval.
Takes a target device as parameter (so it applies to the IPX800 board, not the entities).
You can use developer tools Action page to test with the UI form and device selector, or use the yaml way.

**Example:**

```yaml
action: my_ipx800v3.reload_data
data: {}
target:
  device_id: your_device_id like 8723064826443c1c71e4177d2204eae9
```

### `my_ipx800v3.toggle_input`

Toggle the state of a digital input or output relay on the IPX800 board.
Takes a target entity as parameter (one or more digital input entities).
This service allows you to remotely trigger digital inputs connected to the board.

**Example:**

```yaml
action: my_ipx800v3.toggle_input
data: {}
target:
  entity_id: binary_sensor.your_device_digital_input_name
```

**Multiple inputs:**

```yaml
action: my_ipx800v3.toggle_input
data: {}
target:
  entity_id:
    - binary_sensor.device_digital_input_1
    - binary_sensor.device_digital_input_2
```

### `my_ipx800v3.set_counter_value`

sets a value for a counter on the IPX800 board
target is one or several counter entities for the IPX800 board
**Example :**

```yaml
action: my_ipx800v3.set_counter_value
data:
  value: 1000
target:
  entity_id: sensor.your_device_counter_1
```

### `my_ipx800v3.adjust_counter_value`

Adjust a counter with a positive or negative increment offset
works on counter entities for the IPX800 boar
target is one or several counter entities for the IPX800 board and offset value is in the range (-255 <=> 255).

**Example :**

```yaml
action: my_ipx800v3.adjust_counter_value
data:
  offset: 10
target:
  entity_id: sensor.your_device_counter_1
```

Use these services in automations or scripts for more control.

## Troubleshooting

### Authentication Issues

#### Reauthentication

If your credentials expire or change, Home Assistant will automatically prompt you to reauthenticate:

1. Go to **Settings** → **Devices & Services**
2. Look for **"Action Required"** or **"Configuration Required"** message on the integration
3. Click **"Reconfigure"** or follow the prompt
4. Enter your updated credentials
5. Click Submit

The integration will automatically resume normal operation with the new credentials.

#### Reconfiguring Integration Settings

You can update board options (`Copy names from IPX` and `Automatic PUSH configuration`) at any time:

1. Go to **Settings** → **Devices & Services**
2. Find **My IPX800 V3**
3. Click the **3 dots menu** → **Reconfigure**
4. Update the desired options
5. Click Submit

#### Connection Status

Monitor your connection status with the **API Connection** binary sensor:

- **On** (Connected): Integration is receiving data normally
- **Off** (Disconnected): Connection lost or authentication failed
  - Check the binary sensor attributes for diagnostic information
  - Verify credentials if authentication failed
  - Check network connectivity

### Enable Debug Logging

To enable debug logging for this integration, add the following to your `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.my_ipx800v3: debug
```

### Common Issues

#### Development inside devcontainer or docker

Home assistant by default will see the internal container IP address instead of the IP address of your host on the LAN

1. in that case you can go into HA system / network settings
2. uncheck local network automatic setting option
3. enter the host IP and port that you want to use like : <http://192.168.0.227:8123>

then IPX800 webhook will be correct and your container will be reachable

#### Authentication Errors

If you receive authentication errors:

1. Verify your username and password are correct
2. Check that your account has the necessary permissions
3. Wait for the automatic reauthentication prompt, or manually reconfigure
4. Check the API Connection binary sensor for status

#### Device Not Responding

If your device is not responding:

1. Check the **API Connection** binary sensor - it should be "On"
2. Check your network connection
3. Verify the device is powered on
4. Check the integration diagnostics (Settings → Devices & Services → My IPX800 V3→ 3 dots → Download diagnostics)

## 🤝 Contributing

Contributions are welcome! Please open an issue or pull request if you have suggestions or improvements.

You have two options to set up a development environment — expand below for full details.

<details>
<summary><strong>Development Setup</strong></summary>

Both options provide the same fully-configured environment with Home Assistant, Python 3.14, Node.js LTS, and all necessary tools.

### Option 1: GitHub Codespaces ☁️

Develop directly in your browser without installing anything locally!

1. Click the green **"Code"** button in this repository
2. Switch to the **"Codespaces"** tab
3. Click **"Create codespace on main"**
4. **Wait for setup** (2-3 minutes first time) — everything installs automatically
5. **Review and commit** your changes in the Source Control panel (`Ctrl+Shift+G`)

> [!TIP]
> Codespaces gives you **60 hours/month free** for personal accounts. When you start Home Assistant (`script/develop`), port 8123 forwards automatically.

### Option 2: Local Development with VS Code (Recommended) 💻

#### Prerequisites

You'll need these installed locally:

- **A Docker-compatible container engine** — see options by platform:

  | Option                                                                                                                   | 🍎 macOS | 🐧 Linux | 🪟 Windows | Notes                                                                                                                                                                                                                                     |
  | ------------------------------------------------------------------------------------------------------------------------ | :------: | :------: | :--------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | [Docker Desktop](https://www.docker.com/products/docker-desktop/)                                                        |    ✅    |    ✅    |     ✅     | **Easiest starting point for all platforms.** GUI-based, well-documented, one installer. Uses WSL2 as default backend on Windows (Hyper-V also available). Installation requires admin rights; daily use does not. Free for personal use. |
  | [OrbStack](https://orbstack.dev/) ⭐                                                                                     |    ✅    |    —     |     —      | **Recommended for macOS** once Docker Desktop feels slow. Starts in ~2s, much lighter on RAM/CPU, full Docker API compatibility. Free for personal use.                                                                                   |
  | [Docker CE](https://docs.docker.com/engine/install/) (native) ⭐                                                         |    —     |    ✅    |     —      | **Recommended for Linux.** Install directly via your package manager — no VM, no GUI, no overhead. Free.                                                                                                                                  |
  | [WSL2](https://learn.microsoft.com/windows/wsl/install) + [Docker CE](https://docs.docker.com/engine/install/ubuntu/) ⭐ |    —     |    —     |     ✅     | **Recommended for Windows** once you're comfortable with WSL2. Docker runs natively inside WSL2 — no GUI overhead. Requires one-time WSL2 setup. Free.                                                                                    |
  | [Rancher Desktop](https://rancherdesktop.io/)                                                                            |    ✅    |    ✅    |     ✅     | Open source by SUSE. GUI-based, uses WSL2 on Windows. Good alternative to Docker Desktop. Free.                                                                                                                                           |
  | [Colima](https://github.com/abiosoft/colima)                                                                             |    ✅    |    ✅    |     —      | CLI-only, very lightweight. Good for terminal-focused workflows. Free.                                                                                                                                                                    |

- **VS Code** with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- **Git** — macOS and Linux usually have it already; see below if not, or to get a newer version:
  - **🍎 macOS:** The system Git (`xcode-select --install`) works fine. Recommended: `brew install git` ([Homebrew](https://brew.sh/)) for a current version.
  - **🐧 Linux:** Usually pre-installed. If not: `sudo apt install git` (or your distro's equivalent).
  - **🪟 Windows + WSL2 ⭐:** Install Git _inside WSL2_ with `sudo apt install git`. Git on Windows itself is not needed — VS Code clones and operates entirely within WSL2.
  - **🪟 Windows + Docker Desktop:** Install via `winget install Git.Git` or download [Git for Windows](https://git-scm.com/download/win).
- **Hardware** — the devcontainer runs a full Home Assistant instance including Python tooling:

  |          | Minimum    | Recommended                           |
  | -------- | ---------- | ------------------------------------- |
  | **RAM**  | 8 GB       | 16 GB or more                         |
  | **CPU**  | 4 cores    | 8 cores or more                       |
  | **Disk** | 10 GB free | 20 GB free (SSD strongly recommended) |

> [!TIP]
> **Not sure which Docker option to pick?** Start with [Docker Desktop](https://www.docker.com/products/docker-desktop/) — it works on all platforms, has a GUI, and needs no extra setup. The ⭐ options are faster alternatives once you're comfortable. macOS and Linux offer the best devcontainer experience — containers run with no extra VM layer and file I/O is fast. Windows works well too; this integration uses named container volumes (files live inside WSL2, not on the Windows drive) to keep performance acceptable.

> [!NOTE]
> **New to Dev Containers?** See the [VS Code Dev Containers documentation](https://code.visualstudio.com/docs/devcontainers/containers#_system-requirements) for system requirements and how to install the extension. **Once the extension is installed, you're done** — this repository already ships a complete devcontainer configuration. You don't need to follow the rest of the VS Code guide; the setup steps below are all that's needed.

#### Setup Steps

1. **Clone in a Dev Container:**

   **🍎 macOS / 🐧 Linux:** Clone the repository and open the folder in VS Code → click **"Reopen in Container"** when prompted (or `F1` → **"Dev Containers: Reopen in Container"**).

   **🪟 Windows:** In VS Code, press `F1` → **"Dev Containers: Clone Repository in Named Container Volume..."** and enter the repository URL. This keeps files inside WSL2 for best I/O performance.

2. Wait for the container to build (2-3 minutes first time)

3. **Review and commit** changes in Source Control (`Ctrl+Shift+G`)

4. **Start developing**:

   ```bash
   script/develop  # Home Assistant runs at http://localhost:8123
   ```

> [!NOTE]
> Both Codespaces and local DevContainer provide the exact same experience. The only difference is where the container runs (GitHub's cloud vs. your machine).

</details>

---

## 🤖 AI-Assisted Development

> [!NOTE]
> **Transparency Notice:** This integration was developed with assistance from AI coding agents (GitHub Copilot, Claude, and others). While the codebase follows Home Assistant Core standards, AI-generated code may not be reviewed or tested to the same extent as manually written code. AI tools were used to generate boilerplate code, implement standard integration features (config flow, coordinator, entities), ensure code quality and type safety, and write documentation. If you encounter unexpected behavior, please [open an issue](https://github.com/amg0/ha_ipx800v3/issues) on GitHub.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details..

---

**Made with ❤️ by [@amg0][user_profile]**

---

[commits-shield]: https://img.shields.io/github/commit-activity/y/amg0/ha_ipx800v3.svg?style=for-the-badge
[commits]: https://github.com/amg0/ha_ipx800v3/commits/main
[license-shield]: https://img.shields.io/github/license/amg0/ha_ipx800v3.svg?style=for-the-badge
[maintenance-shield]: https://img.shields.io/badge/maintainer-%40amg0-blue.svg?style=for-the-badge
[releases-shield]: https://img.shields.io/github/release/amg0/ha_ipx800v3.svg?style=for-the-badge
[releases]: https://github.com/amg0/ha_ipx800v3/releases
[user_profile]: https://github.com/amg0
[buymecoffee]: https://buymeacoffee.com/amg0
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=for-the-badge

<!-- Optional badge definitions - uncomment if needed:
[discord]: https://discord.gg/Qa5fW2R
[discord-shield]: https://img.shields.io/discord/330944238910963714.svg?style=for-the-badge
-->
