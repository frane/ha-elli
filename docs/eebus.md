# EEBUS (Elli Charger 2 and first generation)

**English** | [Deutsch](eebus.de.md)

## Setup

1. **Add the wallbox:** Home Assistant finds it on the network (mDNS) and offers it under *Settings → Devices & services* → **Discovered**.

   Manually: *Add integration →* **Elli Charger** → **EEBUS**, with the IP address, the port and the SKI of the wallbox (in its web interface under the EEBUS settings). Port: `4711` on the Elli Charger 2, `4712` on the first generation (ID. Charger, Škoda iV Charger).
2. **Pair:** Home Assistant shows its own SKI. In the wallbox web interface open **Connections → HEMS connection** (*EEBUS-Energiemanager*), select **home-assistant** under **Found EEBUS devices** and pair.
3. Click **Submit** in Home Assistant. The wallbox connects within a few seconds.
4. **Failsafe** (Elli Charger 2 only): set *Failsafe power* and *Failsafe duration* on the device. That is what the wallbox does when Home Assistant is gone (default 22 kW = no limit).

The wallbox works with one EEBUS energy manager at a time. Remove other ones under **HEMS connection**.

Home Assistant keeps its EEBUS certificate in `.storage/elli/`. Keep it: a new certificate means pairing again.

## What the wallbox offers over EEBUS

| | Elli Charger 2 | First generation |
|---|---|---|
| Use cases | power limit (LPC), power measurement (MPC), state (EVSECC); while a car is plugged in also vehicle current limits (OPEV), vehicle measurements (EVCEM), vehicle state (EVCC) | vehicle current limits (OPEV), vehicle measurements (EVCEM), vehicle and wallbox state (EVCC, EVSECC) |
| Measurements | total power; while a car is plugged in also current and power per phase and the charged energy | current per phase, no power, no energy |
| Vehicle | reported while plugged in | reported while plugged in |
| Failsafe | power and duration | none |

## First generation

- **Power:** calculated from the currents × 230 V, because the wallbox reports none. Home Assistant also calculates *Energy (calculated)* in kWh from it.
- **Limit:** set as current per phase on the vehicle. The wallbox resets it on every plug-in and then starts at 6 A. The integration writes the limit again each time (the maximum while *Power limit* is off).
- **Charge state** is already `active` while the car waits for authorization. *Charging* shows whether current flows.
- **Limit without a car:** *Power limit* can be switched on without a car. The limit is kept and written when the next car is plugged in. It survives restarts, also while the switch is off.
- **Maximum:** the wallbox reports its maximum current only while a car is plugged in. The integration remembers it and caps *Charging power limit* at maximum current × phases × 230 V (11 kW on an 11 kW wallbox). Until a car was plugged in once, the cap is 22 kW.
- **Vehicle after connecting:** a car that was already plugged in may not be reported right after the connection comes up. *Charge state* is then `unknown` and the integration asks the wallbox for its devices again after 10, 30 and 60 seconds. If no car turns up, the state becomes `unplugged`.

## Firmware bugs the integration handles

- The Elli Charger 2 ignores limits with a duration.
- It lifts a limit only when it is written as inactive with 0 W.
- It pauses only if the energy manager also offers the EV charging services.
- First generation: right after plug-in it reports empty permitted values; they are treated as unknown, not as 0 A.

Details: [elli-eebus](https://github.com/frane/elli-eebus#elli-firmware-bugs-and-how-elli-eebus-handles-them).

## Troubleshooting

| Problem | Fix |
|---|---|
| Wallbox not found, or home-assistant not listed in the wallbox | Same network, no VLAN in between? mDNS must pass |
| Limit not applied, log says "Adding binding failed" | The wallbox still holds the binding of a removed energy manager: restart the wallbox |
| First generation: port stays closed after a Home Assistant restart | Firmware bug: switch the wallbox off and on at the breaker |
| First generation: no vehicle although one is charging | Unplug and plug in again. Please also send a debug log (below) |
| Anything else | Attach the diagnostics to the issue: *Devices & services → Elli Charger → ⋮ → Download diagnostics*. They contain what the wallbox reports over EEBUS, without serial numbers and SKIs |

### Debug log

*Devices & services → Elli Charger → ⋮ → Enable debug logging*, reproduce the problem, then *Disable debug logging*: the browser downloads the log. Or in `configuration.yaml`:

```yaml
logger:
  logs:
    custom_components.elli: debug
    ellieebus: debug
    pyeebus: debug
```

`ellieebus` logs when the wallbox reports or removes a car, when the devices are read again and which limit is written on a plug-in. `pyeebus` adds the connection states and every message received from the wallbox.
