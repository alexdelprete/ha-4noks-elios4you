# HA Custom Component for 4-noks Elios4you energy monitoring device

<!-- BEGIN SHARED:repo-sync:badges -->
<!-- Synced by repo-sync on 2027-01-01 -->

[![GitHub Release](https://img.shields.io/github/v/release/alexdelprete/ha-4noks-elios4you?style=for-the-badge)](https://github.com/alexdelprete/ha-4noks-elios4you/releases)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-donate-yellow?style=for-the-badge&logo=buy-me-a-coffee)](https://www.buymeacoffee.com/alexdelprete)
[![Tests](https://img.shields.io/github/actions/workflow/status/alexdelprete/ha-4noks-elios4you/test.yml?style=for-the-badge&label=Tests)](https://github.com/alexdelprete/ha-4noks-elios4you/actions/workflows/test.yml)
[![Coverage](https://img.shields.io/codecov/c/github/alexdelprete/ha-4noks-elios4you?style=for-the-badge)](https://codecov.io/gh/alexdelprete/ha-4noks-elios4you)
[![GitHub Downloads](https://img.shields.io/github/downloads/alexdelprete/ha-4noks-elios4you/total?style=for-the-badge)](https://github.com/alexdelprete/ha-4noks-elios4you/releases)

<!-- END SHARED:repo-sync:badges -->

_This project is not endorsed by, directly affiliated with, maintained, authorized, or sponsored by 4-noks / Astrel Group_

## Introduction

HA Custom Component to integrate data from
[4-noks Elios4you](https://www.4-noks.com/product-categories/solar-photovoltaic-en/elios4you-en/?lang=en)
products.
Tested personally on my
[Elios4you Pro](https://www.4-noks.com/shop/elios4you-en/elios4you-pro/?lang=en)
to monitor tha main 3-phase 6kw line, plus my 7.5kW photovoltaic system.

![image](https://github.com/alexdelprete/ha-4noks-elios4you/assets/7027842/70bb7791-8d01-4fc2-bef6-9a9110558c0b)

Elio4you is a great product, it provides very reliable measurements, but it has no documented
local API to get the energy data. Luckily, 3y ago I found
[this great article](https://www.hackster.io/daveVertu/reverse-engineering-elios4you-photovoltaic-monitoring-device-458aa0)
by Davide Vertuani, that reversed-engineered how the official mobile app communicated with the
device to fetch data, and found out it's a tcp connection on port 5001, through which the app
sent specific commands to which the device replies with data. That was a great find by Davide,
and I initially used Node-RED to create a quick integration like Davide suggested in the article:
I completed a full integration in 1 day and was rock solid, Node-RED is fantastic. :)

![image](https://github.com/alexdelprete/ha-4noks-elios4you/assets/7027842/46eb022f-1da0-48eb-ad70-46832bfa2f4e)

One month ago I decided to port the Node-RED integration to an HA Custom Component, because in
the last 2 years I developed my first HA component to monitor ABB/FIMER inverters, and now I'm
quite knowledgable on custom component developement (learned a lot thanks to the dev community
and studying some excellent integrations).

So finally here we are with the first official version of the HA custom integration for Elios4you devices. :)

### Features

- Installation/Configuration through Config Flow UI
- Sensor entities for all data provided by the device (I don't even know what some of the ones
  in the diagnostic category specifically represent)
- Switch entity to control the device internal relay
- Configuration options: Name, hostname, tcp port, polling period
- Options flow: change polling period at runtime without restart
- Reconfigure flow: change connection settings (name, host, port) with automatic reload
- Repair notifications: connection issues are surfaced in Home Assistant's repair system
- Enhanced recovery notifications: detailed timing info (downtime, script execution) with persistent acknowledgment
- Device triggers: automate based on device connection events (unreachable, not responding, recovered)
- Diagnostics: downloadable diagnostics file for troubleshooting

### Technical Architecture

The integration is split into two layers that talk to the device via `telnetlib3`:

- **`api.py`** — a thin protocol/parser. It formats the `@dat` / `@sta` / `@inf` / `@rel`
  commands, parses the responses, and exposes the data that backs every sensor.
- **`connection_manager.py`** — owns the single TCP connection to the device, serialises every
  command, and decides when to reconnect, retry, abort, or back off.

The split exists because the Elios4you's embedded TCP stack has very few socket slots and
becomes unresponsive ("deaf") if it's hammered with reconnects. The `ConnectionManager` enforces
gentle behaviour through an explicit state machine
(`DISCONNECTED → CONNECTING → READY → BACKOFF`, terminal `CLOSED` on unload):

- **Async I/O** — every operation yields to the Home Assistant event loop; no blocking calls
- **Connection reuse** — the same TCP session is kept open for up to 90 s, so the default 60 s
  poll cadence usually shares one socket instead of opening a new one each time
- **Single retry** on transient command failures (silent timeout, mid-command transport error);
  the manager closes the failed socket with a **TCP RST** (`SO_LINGER` 0, then `transport.abort()`)
  so the device frees its slot immediately, even when its telnet task is wedged and would never
  close its side after a normal FIN
- **Bounded close** — `wait_closed()` is capped so a misbehaving device cannot hang the integration
- **Exponential backoff** after 3 consecutive failures (5 s → 60 s). While in backoff, the
  manager refuses to even attempt a new connection, giving the device a chance to recover
- **Serialised access** — a single `asyncio.Lock` means polls and switch commands never race
- **Structured logging** — every state transition and connection event is logged with the
  `(ConnMgr.*)` prefix (see Troubleshooting below)
- **Automatic discovery**: a new Elios4you appears as a *Discovered* card in
  **Settings > Devices & services**, and the add-integration form pre-fills the address of a
  device that isn't configured yet. See [Discovery](#discovery) below
- **ZigBee radio diagnostics** — Red Cap channel and PAN ID as disabled-by-default sensors,
  for diagnosing accessory interference issues
- **Diagnostic sensors** — 12 metrics (state, consecutive failures, silent timeouts, forced
  aborts, reuse hits, etc.) are exposed as opt-in sensors under the device's Diagnostic
  section so you can watch what the manager is doing without enabling debug logs

### Known Limitations

- **Single device per integration instance**: Each Elios4you device requires a separate
  integration instance. To monitor multiple devices, add the integration multiple times.
- **Smart RC accessories lose recent energy counts on power loss** (device limitation): the
  accessory persists its Wh counter only periodically (observed: an internal save roughly
  every couple of hours). After mains power is lost — a blackout, or unplugging the socket —
  it resumes from the last save, so the counter comes back *lower* by whatever accumulated
  since. The integration cannot detect this (the low value arrives from an online accessory,
  indistinguishable from a legitimate reading); Home Assistant statistics follow the counter
  down, verified in a real 35-minute blackout where the sum tracked the decrease exactly with
  no phantom jumps. Understated, never inflated. Re-pairing is the more drastic variant: it
  zeroes the counter entirely (documented below).
- **The accessory Relay state is not a reachability indicator**: it reports the last state
  the accessory declared and keeps it when the accessory is physically unplugged. Automations
  that care whether an accessory is actually reachable must watch its **Online** binary
  sensor, not Relay.
- **Accessory relays are read-only**: the telnet protocol offers no verified command to switch
  an accessory relay (`@rel <n>` addressing was tested on real hardware and is silently
  ignored by the device). Relay control remains exclusive to the 4-noks app.
- **Accessory identity is the slot, not the device**: the protocol exposes no per-accessory
  serial (the ZigBee device-type field reads the same for identical models), so entities are
  keyed on the pairing slot (`devha0`, `devha1`, …). A **replacement accessory paired into a
  previously used slot inherits everything** from the old one: entity IDs, custom names,
  energy history, and even enable/disable preferences — deleting the old entities first does
  not help, because Home Assistant restores the stored settings when the same unique ID
  reappears. When swapping hardware, rename or clean up deliberately and expect the energy
  counter to restart (see next point). Slots are sticky: un-pairing an accessory does not
  renumber the others.
- **Re-pairing an accessory zeroes its internal energy counter** (device behavior): the Wh
  total restarts from 0, which Home Assistant statistics register as a meter reset. Same
  family as the counter loss on power failure above, but user-triggered.

<!-- BEGIN SHARED:repo-sync:installation -->
<!-- Synced by repo-sync on 2027-01-01 -->

<!-- ha-marketplace:exclude-start -->

## Installation

### Marketplace (Recommended)

Home Assistant 2026.11 and later ship the Marketplace, which replaces HACS. If this
integration is not listed in the catalog, add the repository by link:

1. Open **Settings** → **Marketplace** in your Home Assistant instance (administrators only;
   custom repositories require a GitHub connection)
1. Select **Add from link** in the upper-right corner
1. Enter `https://github.com/alexdelprete/ha-4noks-elios4you` and select **Add**
1. Open the repository page, select **Install**, review the version and confirm
1. Restart Home Assistant when a repair asks you to, then add the integration under
   **Settings** → **Devices & services**

### Manual Installation

1. Download the latest release from [GitHub Releases](https://github.com/alexdelprete/ha-4noks-elios4you/releases)
1. Extract the `custom_components/4noks_elios4you` folder
1. Copy it to your Home Assistant `config/custom_components/` directory
1. Restart Home Assistant

<!-- ha-marketplace:exclude-end -->

<!-- END SHARED:repo-sync:installation -->

## Installation through HACS

This integration is available in [HACS][hacs] official repository. Click this button to open
HA directly on the integration page so you can easily install it:

[![Quick installation link](https://my.home-assistant.io/badges/hacs_repository.svg)][my-hacs]

1. Either click the button above, or navigate to HACS in Home Assistant and:
   - 'Explore & Download Repositories'
   - Search for '4-noks Elios4You'
   - Download
2. Restart Home Assistant
3. Go to Settings > Devices and Services > Add Integration
4. Search for and select '4-noks Elios4You' (if the integration is not found, do a hard-refresh (ctrl+F5) in the browser)
5. Proceed with the configuration

## Manual Installation

Download the source code archive from the release page. Unpack the archive and copy the
contents of custom_components folder to your home-assistant config/custom_components folder.
Restart Home Assistant, and then the integration can be added and configured through the native
integration setup UI. If you don't see it in the native integrations list, press ctrl-F5 to
refresh the browser while you're on that page and retry.

## Discovery

Home Assistant finds Elios4you devices in two complementary ways. Both use the device's
undocumented UDP-5002 discovery protocol: the device answers `HELLO <serial>`, and the serial is
what identifies it.

- **DHCP**: Home Assistant's built-in DHCP watcher notices the device when it joins the
  network. It matches on the hostname the device sends (`E4U-<serial>`, e.g. `E4U-5EA27546`) or
  on the MAC prefix of its WiFi module (`20:F8:5E`). Other products use the same module, so the
  integration also sends the device a UDP probe, and anything that doesn't answer as an
  Elios4you is silently ignored. This works before the integration is set up at all.
- **Periodic broadcast**: once at least one device is configured, the integration broadcasts
  at startup and every 15 minutes. This finds further devices, including ones with a static IP
  that never use DHCP.

A device found this way shows up as a **Discovered** card. Confirming it asks only for a name.
The connection is tested over telnet before the device is added, using port 5001 and the
default polling period (change the period afterwards with **Configure**). Devices that are
already configured are recognised by serial and never offered again. If a configured device
gets a new IP address, the integration follows it automatically. This only applies when the
device was configured by IP address. A configured hostname is left alone.

Discovery is also the only source of the device's **MAC address**, because the device never
reports it over telnet. The MAC is saved in the config entry in either of two ways, whichever
comes first:

- **Periodic broadcast**: after the UDP exchange, the integration reads the device's MAC from
  the Home Assistant host's ARP table (`/proc/net/arp`). This works within 15 minutes of startup
  whenever HA and the device are on the same LAN segment.
- **DHCP**: when Home Assistant sees the device's DHCP request, for example after a reboot or a
  recovery-script kick.

If HA and the device are on different subnets, or HA runs in bridge-mode Docker, the ARP table
has no entry for the device and the MAC comes from DHCP only. Until the MAC is known, the
`mac_address` script variable and event field are empty. The integration never guesses it.

Once known, the MAC is registered as the device's network connection. It shows on the device
page, and Home Assistant's DHCP watcher then follows the device by MAC as well. A router
integration that tracks the same MAC keeps its own separate device.

Discovery is best-effort, and manual setup always works. The broadcast and the add-integration
pre-fill need Home Assistant to have LAN broadcast access: HA OS, Supervised and
host-networked containers are fine. HA in Docker *bridge* networking cannot broadcast to the
LAN, so there the DHCP path is the only way a device gets discovered.

## Configuration

Configuration is done via config flow right after adding the integration. The integration
provides two ways to modify settings after initial setup:

### Options Flow (Configure button)

Change runtime options without restarting Home Assistant:

| Option | Description | Default |
|--------|-------------|---------|
| **Recovery script** | Script to run when device stops responding. See Recovery Script below | None |
| **Enable repair notifications** | Show persistent notifications when device recovers from failures | Enabled |
| **Failures before notification** | Number of consecutive failures before triggering repair notification (1-10) | 3 |
| **Polling period** | Frequency in seconds to read data and update sensors (30-600) | 60 |

#### Recovery Script

You can configure a script that automatically runs when the device becomes unreachable. This
is useful for automated recovery actions like restarting your WiFi router or power-cycling
network equipment.

**Setup:**

1. Create a script in Home Assistant (e.g., `script.restart_wifi`)
2. In the integration's Options flow, select the script from the dropdown
3. When failures exceed the threshold, the script will execute automatically

**Available Variables:**

The script receives these variables that you can use in your automation:

| Variable | Description | Example |
|----------|-------------|---------|
| `device_name` | The configured device name | "Elios4you Pro" |
| `host` | IP address or hostname | "192.168.1.100" |
| `port` | TCP port number | 5001 |
| `serial_number` | Device serial number | "5EA27546" |
| `mac_address` | Device MAC address, learned by [discovery](#discovery); empty until then | "20:f8:5e:a2:75:46" |
| `failures_count` | Number of consecutive failures | 3 |
| `failure_type` | `device_not_responding` or `device_unreachable` (see below) | "device_unreachable" |
| `udp_reachable` | `true` if the device answered the UDP liveness probe | true |

**Example Script:**

```yaml
script:
  restart_elios_wifi:
    alias: "Restart Elios WiFi AP"
    sequence:
      - service: switch.turn_off
        target:
          entity_id: switch.wifi_ap_power
      - delay:
          seconds: 10
      - service: switch.turn_on
        target:
          entity_id: switch.wifi_ap_power
      - service: notify.mobile_app
        data:
          title: "Elios4you Recovery"
          message: "Restarted WiFi AP for {{ device_name }} after {{ failures_count }} failures"
```

Use `failure_type` to pick the right action. For example, restart the WiFi access point only
when the device is still on the network but its telnet service is wedged
(`failure_type == 'device_not_responding'`). Or power-cycle the device when it has dropped off
the network entirely.

#### UDP Liveness Check

When the failures threshold is reached, the integration sends one extra probe to the device on
UDP port 5002 (the same protocol used by discovery) before it fires triggers, opens the repair
issue or runs the recovery script. It tries up to 3 times, waiting 1.5 s for each answer. The
device keeps answering on this port even when its telnet service on TCP 5001 is wedged, so the
probe separates two very different failures:

| Probe result | Classification | Meaning |
|--------------|----------------|---------|
| Device answers | `device_not_responding` | Online, telnet wedged ("deaf device"): reconnect WiFi or power cycle |
| No answer | From the telnet error | Usually `device_unreachable`: device powered off or off the network |

A UDP answer can only upgrade *unreachable* to *not responding*, never the reverse. If a firewall
drops UDP 5002, classification falls back to the telnet error alone, as in earlier versions.
The probe runs once per outage, and its last result is included in the diagnostics download.

> The probe uses UDP rather than ping on purpose. Field captures (PR #182) showed the device's
> ICMP replies timing out while UDP 5002 answered normally. They also showed replies arriving
> only on the second attempt, which is why the probe retries.

### Reconfigure Flow (3-dot menu > Reconfigure)

Change connection settings - the integration will automatically reload:

- **Custom name**: custom name for the device, used as prefix for sensors created by the component
- **IP/hostname**: IP/hostname of the device. The device is identified by its serial number,
  not its address, so changing it keeps all entities and history. Reconfigure refuses an
  address that answers with a different serial. A device configured by IP address is also
  followed automatically when discovery sees it at a new address (see [Discovery](#discovery))
- **TCP port**: TCP port of the device. tcp/5001 is the only known working port, but left configurable

![Config](https://github.com/alexdelprete/ha-4noks-elios4you/assets/7027842/cbe045c6-8753-4c52-9d50-97de983d18b0)

## Sensor view

![Config](https://raw.githubusercontent.com/alexdelprete/ha-4noks-elios4you/master/gfxfiles/elios4you_sensors.gif)

## Device Triggers

The integration provides device triggers that allow you to create automations based on device
connection events. These triggers fire when the Elios4you device experiences connectivity
issues or recovers from them.

### Available Triggers

| Trigger | Description |
|---------|-------------|
| **Device unreachable** | Device cannot be reached: telnet failed and the UDP liveness probe got no answer |
| **Device not responding** | Device is on the network (or answers the UDP liveness probe) but telnet does not respond |
| **Device recovered** | Fires when the device starts responding again after a failure |

### How to Use Device Triggers

1. Go to **Settings > Automations & Scenes > Create Automation**
2. Click **Add Trigger** and select **Device**
3. Select your Elios4you device
4. Choose from the available triggers (e.g., "Device unreachable")

### Device Trigger Automation Example

Get notified when your Elios4you device goes offline and comes back online:

```yaml
automation:
  - alias: "Elios4you Device Offline Alert"
    trigger:
      - platform: device
        domain: 4noks_elios4you
        device_id: YOUR_DEVICE_ID
        type: device_unreachable
    action:
      - service: notify.mobile_app
        data:
          title: "Elios4you Offline"
          message: "The Elios4you device is unreachable. Check network connection."

  - alias: "Elios4you Device Recovered"
    trigger:
      - platform: device
        domain: 4noks_elios4you
        device_id: YOUR_DEVICE_ID
        type: device_recovered
    action:
      - service: notify.mobile_app
        data:
          title: "Elios4you Online"
          message: "The Elios4you device is back online and responding."
```

### Recovery Notifications

When the device recovers from a failure, the integration creates a persistent repair notification with detailed timing information:

- **Failure started**: When the issue began
- **Script executed**: When the recovery script ran (if configured in options)
- **Recovery time**: When the device became responsive again
- **Total downtime**: Duration of the outage (e.g., "5m 23s")

These notifications appear in **Settings > System > Repairs** and require user acknowledgment to dismiss.

## Automation Examples

Here are some practical automation examples using the Elios4you sensors.

### Solar Production Alert

Get notified when your solar panels start producing energy in the morning:

```yaml
automation:
  - alias: "Solar Production Started"
    trigger:
      - platform: numeric_state
        entity_id: sensor.elios4you_produced_power
        above: 0.1
    condition:
      - condition: sun
        after: sunrise
    action:
      - service: notify.mobile_app
        data:
          title: "Solar Production"
          message: "Solar panels are now producing {{ states('sensor.elios4you_produced_power') }} kW"
```

### High Power Consumption Warning

Alert when power consumption exceeds a threshold:

```yaml
automation:
  - alias: "High Power Consumption Alert"
    trigger:
      - platform: numeric_state
        entity_id: sensor.elios4you_consumed_power
        above: 5.0
        for:
          minutes: 5
    action:
      - service: notify.mobile_app
        data:
          title: "High Power Usage"
          message: "Power consumption is {{ states('sensor.elios4you_consumed_power') }} kW for 5 minutes"
```

### Energy Dashboard Integration

Add sensors to the Home Assistant Energy Dashboard:

1. Go to **Settings > Dashboards > Energy**
2. Under "Solar Panels", add `sensor.elios4you_produced_energy`
3. Under "Grid consumption", add `sensor.elios4you_bought_energy`
4. Under "Return to grid", add `sensor.elios4you_sold_energy`

### Daily Energy Summary

Send a daily summary of energy production and consumption:

```yaml
automation:
  - alias: "Daily Energy Summary"
    trigger:
      - platform: time
        at: "21:00:00"
    action:
      - service: notify.mobile_app
        data:
          title: "Daily Energy Report"
          message: >
            Today's peak: {{ states('sensor.elios4you_daily_peak') }} kW
            Self-consumption: {{ states('sensor.elios4you_self_consumed_power') }} kW
```

### Relay Control Based on Production

Automatically enable the relay when solar production exceeds consumption:

```yaml
automation:
  - alias: "Enable Relay on Excess Solar"
    trigger:
      - platform: template
        value_template: >
          {{ states('sensor.elios4you_produced_power') | float >
             states('sensor.elios4you_consumed_power') | float + 1.0 }}
    action:
      - service: switch.turn_on
        target:
          entity_id: switch.elios4you_relay

  - alias: "Disable Relay on Low Solar"
    trigger:
      - platform: template
        value_template: >
          {{ states('sensor.elios4you_produced_power') | float <
             states('sensor.elios4you_consumed_power') | float }}
    action:
      - service: switch.turn_off
        target:
          entity_id: switch.elios4you_relay
```

## Troubleshooting

### Smart RC Accessories

All of the following come from real-hardware testing — none of them are integration bugs, but
they look like integration bugs when you hit them:

- ⚠️ **Saving settings in the 4-noks app opens the accessory relay — and leaves it open.**
  Verified on real hardware: pressing *Save* on an accessory's settings screen (even with
  nothing changed) opens the relay, and it does **not** close again by itself — the load stays
  dead until someone turns it back on. Do not touch accessory settings while a critical load
  (NAS, PC, freezer) is powered through the socket. An automation on the accessory's Relay
  binary sensor can alert you if this happens.
- ⚠️ **The per-socket operating mode (Manual/Automatic/Timer) can silently revert to
  Automatic** — observed after a network reconfiguration — and the device does not report the
  mode over the local protocol at all, so no integration can detect or alert on this. If a
  socket must never switch on its own (Automatic mode switches the relay under load, which is
  suspected in a relay-failure case), periodically verify the mode in the app, socket by
  socket.
- **"Relay reports open but the load is still powered."** Observed in the field on a ZR-PLUG
  that had been switching under load in Automatic mode for months: the firmware got stuck
  believing the relay was open (power/energy/relay all reported zero) while the socket stayed
  live. **Factory-reset the accessory (hold its button ~10 s) and re-pair it before assuming
  a hardware failure** — the reset restored full function in the observed case.
- **"Home Assistant and the 4-noks app show different values."** The app's Smart RC screen
  does not refresh while it is open — it can show 0 W for minutes while the integration reads
  the live value continuously. Navigate away and back in the app to force a refresh before
  comparing.
- **Pairing quirks (app-side)**: pairing needs *two* button presses — ~10 s to reset, then
  ~3 s to actually start pairing; the app's "wait for the blue blinking" instruction refers
  to an LED state this hardware does not have (its LED table has no blue at all); and the app
  may report "Pairing failed — radio module not responding" even when pairing succeeded (the
  accessory appears in Home Assistant regardless — the integration follows the device data,
  not the app). A freshly paired accessory also has an **empty name** until you set one in
  the app: the "Accessory N" label the app shows is generated, not stored on the device.

### Enabling Debug Logging

Add this to your `configuration.yaml` to enable debug logging:

```yaml
logger:
  default: info
  logs:
    custom_components.4noks_elios4you: debug
```

Restart Home Assistant and check the logs in **Settings > System > Logs**.

### Getting the Full Debug Log

When reporting issues, a full debug log is essential for diagnosis. Follow these steps to capture a complete log:

#### Step 1: Enable Debug Logging

Add the logger configuration above to your `configuration.yaml` file, then restart Home Assistant.

#### Step 2: Reproduce the Issue

After restart, wait for the issue to occur or manually trigger it. For connection problems,
this usually happens within 1-2 polling cycles (60-120 seconds by default).

#### Step 3: Download the Full Log

**Method A: Via Home Assistant UI**

1. Go to **Settings > System > Logs**
2. Click the **Download Full Log** button (top right corner)
3. Save the `home-assistant.log` file

**Method B: Direct File Access**

Access the log file directly from your Home Assistant config directory:

- **Home Assistant OS/Supervised**: `/config/home-assistant.log`
- **Docker**: `<config_mount>/home-assistant.log`
- **Core**: `~/.homeassistant/home-assistant.log`

#### Step 4: Filter Relevant Entries

The full log contains entries from all integrations. To extract only Elios4you entries:

**Linux/macOS:**

```bash
grep "4noks_elios4you" home-assistant.log > elios4you_debug.log
```

**Windows PowerShell:**

```powershell
Select-String -Path home-assistant.log -Pattern "4noks_elios4you" | Out-File elios4you_debug.log
```

**Windows Command Prompt:**

```cmd
findstr "4noks_elios4you" home-assistant.log > elios4you_debug.log
```

#### Understanding Log Messages

The integration uses structured logging with this format:

```text
(function_name) [context_key=value]: message
```

**Example log entries:**

```text
DEBUG (async_get_data): ========== READ CYCLE START ==========
DEBUG (ConnMgr.transition) [from_state=disconnected, to_state=connecting, reason=open_new]: State change
DEBUG (ConnMgr._ensure_connected) [host=192.168.1.100, port=5001, timeout=5.0]: Opening new connection
INFO  (ConnMgr._ensure_connected) [host=192.168.1.100, port=5001]: Connection established
DEBUG (ConnMgr.execute) [cmd=@dat, state=ready, attempts=2]: Command requested
DEBUG (ConnMgr._can_reuse) [age_seconds=58.3, reuse_window=90.0]: Connection exceeded reuse window
DEBUG (ConnMgr._close_safely) [previous_state=ready]: Connection aborted (RST sent)
WARN  (ConnMgr._record_failure) [consecutive_failures=3, backoff_seconds=5.0, last_error=silent_timeout]: Entering BACKOFF
ERROR (async_get_data) [host=192.168.1.100]: TelnetConnectionError - Connection timed out
```

**Key prefixes to look for:**

| Prefix | What it logs |
|--------|--------------|
| `(ConnMgr.transition)` | State machine transitions (DISCONNECTED → READY → BACKOFF …) |
| `(ConnMgr._ensure_connected)` | Connection open / reuse decisions |
| `(ConnMgr._close_safely)` | Connection close (RST on errors, FIN on unload) |
| `(ConnMgr.execute)` | Per-command lifecycle: send, retry, success/failure |
| `(ConnMgr._record_failure)` | Failure counters + entering backoff |
| `(async_get_data)` | Top-level read cycle (calls @dat / @sta / @inf) |
| `(telnet_set_relay)` | Relay switch commands |
| `(async_setup_entry)` | Integration startup |
| `(async_unload_entry)` | Integration shutdown |

To target only the connection manager (skip the higher-level integration logs):

```yaml
logger:
  default: warning
  logs:
    custom_components.4noks_elios4you.connection_manager: debug
```

**Diagnostic sensors (no log analysis required):** the integration exposes 12 sensors under
the device's Diagnostic section. **Four are enabled by default** so connection health is
visible out of the box:

- `Connection State` — current link state (`ready` / `connecting` / `backoff` / …).
- `Connection Consecutive Failures` — failure streak; non-zero means recovery is struggling.
- `Connection Silent Timeouts` — counts auto-recovered "device went deaf" events. This is the
  **only** sensor that surfaces them: silent timeouts are retried transparently, so they leave
  `Connection State` at `ready` and `Connection Consecutive Failures` at `0`. Watch this
  counter to know whether the device is still going deaf under the hood.
- `Connection Last Error` — last error message (empty when healthy); the most useful field when
  filing a bug report.

The remaining eight (`Connection Backoff Remaining`, `Connection Reuse Hits`,
`Connection Connects Succeeded / Connect Failures`, `Connection Commands Sent / Failed /
Retried`, `Connection Forced Aborts`) are opt-in — enable them from the device page when you
want deeper telemetry. They make recurring problems visible without grepping logs.

#### Temporary Debug Logging (No Restart Required)

For quick debugging without restarting, use the **Logger** integration service:

1. Go to **Developer Tools > Services**
2. Select service: `logger.set_level`
3. Enter this YAML:

   ```yaml
   service: logger.set_level
   data:
     custom_components.4noks_elios4you: debug
   ```

4. Click **Call Service**

Debug logging is now enabled until the next restart. To disable:

```yaml
service: logger.set_level
data:
  custom_components.4noks_elios4you: info
```

### Repair Notifications

The integration uses Home Assistant's repair system to notify you of connection issues. If
the device becomes unreachable, you'll see a repair notification in
**Settings > System > Repairs** with troubleshooting steps.

### Common Issues

#### Sensors Show "Unavailable"

**Cause:** The device is not responding to telnet commands.

**Solutions:**

1. Verify the device is powered on and connected to the network
2. Check that the IP address is correct in the integration configuration
3. Ensure no firewall is blocking port 5001
4. Try pinging the device: `ping <device_ip>`. A failed ping is not conclusive, because the device
   sometimes drops ICMP while it is otherwise fine. The repair issue tells you whether the device
   answered the UDP liveness probe
5. Verify the device's WiFi connection is stable

#### Device Becomes "Deaf" Periodically

**Cause:** The device's embedded system can become overwhelmed by too many connections.

**Solutions:**

1. Ensure only one integration instance is polling the device
2. Close the official Elios4you mobile app when not in use
3. Increase the polling interval to 120 seconds or more in Options
4. Configure a recovery script to restart your WiFi access point

#### Connection Errors After HA Restart

**Cause:** The device may have stale connections from the previous session.

**Solutions:**

1. Wait 2-3 minutes for old connections to time out
2. If issues persist, power cycle the Elios4you device
3. Check for other services polling the device (Node-RED, etc.)

### Opening an Issue

If you encounter problems, please open an issue on GitHub with:

1. **Debug logs** - Enable debug logging (see above) and capture relevant log entries
2. **Diagnostics file** - Download from **Settings > Devices & Services > 4-noks Elios4you > 3-dot menu > Download diagnostics**
3. **Home Assistant version** - Found in **Settings > About**
4. **Integration version** - Found in **HACS > 4-noks Elios4you**
5. **Problem description** - What you expected vs what happened

[Open an issue on GitHub](https://github.com/alexdelprete/ha-4noks-elios4you/issues/new)

## Development

This project uses a comprehensive test suite with 98% code coverage:

```bash
# Install development dependencies
pip install -e ".[dev]"

# Run tests with coverage
pytest tests/ --cov=custom_components/4noks_elios4you --cov-report=term-missing -v

# Run linting
ruff format .
ruff check . --fix
```

**CI/CD Workflows:**

- **Tests**: Runs pytest with coverage on every push/PR to master
- **Lint**: Runs ruff format, ruff check, and ty type checker
- **Validate**: Runs hassfest and HACS validation
- **Release**: Automatically creates ZIP on GitHub release publish

<!-- BEGIN SHARED:repo-sync:contributing -->
<!-- Synced by repo-sync on 2027-01-01 -->

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
1. Create a feature branch (`git checkout -b feature/my-feature`)
1. Make your changes
1. Run linting: `pre-commit run --all-files`
1. Commit your changes (`git commit -m "feat: add my feature"`)
1. Push to your branch (`git push origin feature/my-feature`)
1. Open a Pull Request

Please ensure all CI checks pass before requesting a review.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the development environment (devcontainer, tests, live
Home Assistant instance) and the Windows caveats.

<!-- END SHARED:repo-sync:contributing -->

## Coffee

_If you like this integration, I'll gladly accept some quality coffee, but please don't feel obliged._ :)

[![BuyMeCoffee][buymecoffee-button]][buymecoffee]

<!-- BEGIN SHARED:repo-sync:license -->
<!-- Synced by repo-sync on 2027-01-01 -->

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

<!-- END SHARED:repo-sync:license -->

---

[buymecoffee]: https://www.buymeacoffee.com/alexdelprete
[buymecoffee-shield]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-white?style=for-the-badge&logo=buymeacoffee&logoColor=white
[buymecoffee-button]: https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=☕&slug=alexdelprete&button_colour=FFDD00&font_colour=000000&font_family=Lato&outline_colour=000000&coffee_colour=ffffff
[hacs]: https://hacs.xyz
[my-hacs]: https://my.home-assistant.io/redirect/hacs_repository/?owner=alexdelprete&repository=ha-4noks-elios4you&category=integration
[forum-shield]: https://img.shields.io/badge/community-forum-darkred?style=for-the-badge
[forum]: https://community.home-assistant.io/t/custom-component-4-noks-elios4you-data-integration/692883?u=alexdelprete
[releases-shield]: https://img.shields.io/github/v/release/alexdelprete/ha-4noks-elios4you?style=for-the-badge&color=darkgreen
[releases]: https://github.com/alexdelprete/ha-4noks-elios4you/releases
[tests-shield]: https://img.shields.io/github/actions/workflow/status/alexdelprete/ha-4noks-elios4you/test.yml?style=for-the-badge&label=Tests
[tests]: https://github.com/alexdelprete/ha-4noks-elios4you/actions/workflows/test.yml
[coverage-shield]: https://img.shields.io/codecov/c/github/alexdelprete/ha-4noks-elios4you?style=for-the-badge&token=BWMCFFPJ9J
[coverage]: https://codecov.io/github/alexdelprete/ha-4noks-elios4you
[downloads-shield]: https://img.shields.io/github/downloads/alexdelprete/ha-4noks-elios4you/total?style=for-the-badge
[downloads]: https://github.com/alexdelprete/ha-4noks-elios4you/releases
