# Pi service (proflame2d)

Runs the fireplace from a Raspberry Pi with a CC1101 on SPI. It takes MQTT commands, sends
radio frames, and enforces the auto-off timer. Its topics and safety rules match
`esp32s3_mqtt_rest`, so you can test either build the same way. See
[interfaces.md](interfaces.md).

**Status: tested with a fake radio and a real Mosquitto. Never run on a Pi or with a real
CC1101, and nothing has been transmitted.**

It can't run inside zwave-js-ui, which only drives Z-Wave controllers. It runs beside it, as
its own container.

## How it fits together

```
Home Assistant --MQTT--> Mosquitto --MQTT--> proflame2d --SPI--> CC1101 ~~315 MHz~~> fireplace
 (in the cluster)        |<------- on the Pi, Docker Compose ----->|
```

Setup is the `proflame2_fireplace` role in `SturgeonTechnologies/OPS_ansible`
(`docs/provision_fireplace.md` there). To connect it to HA, see
[home_assistant.md](home_assistant.md).

## Code

| Path | What it does |
| --- | --- |
| `pi/proflame2d/frame.py` | Frame encoder. A test checks it gives the same bytes as the C++ one. |
| `pi/proflame2d/controller.py` | State, command checks, auto-off timer. |
| `pi/proflame2d/cc1101.py` | CC1101 driver over `spidev`. |
| `pi/proflame2d/service.py` | Main loop and MQTT. |
| `pi/proflame2d/discovery.py` | Home Assistant discovery messages. |
| `pi/proflame2d/store.py` | Saves state and the timer across restarts. |
| `pi/proflame2d/config.py` | Settings, from environment variables. |

## Settings

| Variable | Default | What it is |
| --- | --- | --- |
| `PROFLAME2_SERIAL` | required | Remote serial, hex. In `remote_identity.h`. |
| `PROFLAME2_ERR1_C`, `_ERR1_D`, `_ERR2_C`, `_ERR2_D` | required | Checksum constants, one hex digit each. Also in `remote_identity.h`. |
| `PROFLAME2_MQTT_HOST` | required | Broker address. |
| `PROFLAME2_MQTT_PORT` | `1883` | |
| `PROFLAME2_MQTT_USER`, `_MQTT_PASSWORD` | empty | Broker login. |
| `PROFLAME2_BASE_TOPIC` | `home/fireplace` | Topic prefix. |
| `PROFLAME2_DISCOVERY_PREFIX` | `homeassistant` | HA's discovery prefix. |
| `PROFLAME2_AUTO_OFF_MINUTES` | `240` | 1-720. |
| `PROFLAME2_FREQUENCY_KHZ` | `314973` | 300000-348000. |
| `PROFLAME2_TX_POWER` | `low` | `low`, `mid` or `high`: about -10, 0 or +10 dBm. |
| `PROFLAME2_SPI_BUS`, `_SPI_DEVICE` | `0`, `0` | `/dev/spidev0.0`, which is CE0. |
| `PROFLAME2_STATE_FILE` | `/data/state.json` | Keep this on a volume. |
| `PROFLAME2_HEARTBEAT_FILE` | `/run/proflame2/heartbeat` | Read by the container health check. |

The image holds no identity or credentials.

## What it does when things go wrong

- **MQTT or Home Assistant down:** the timer still runs, because it's in this service.
- **Service stopped or container restarted:** if the fire is on, it sends off 3 times first.
  **Redeploying the container therefore turns the fireplace off.**
- **Service crashed:** nothing is sent on startup. State comes back from `/data`, and the
  timer keeps its original end time, so crash loops can't extend it. If the time passed
  while it was down, it sends off.
- **No CC1101, or bad wiring:** the service keeps running and retries every 30 s. Turning
  the fire on is refused, and HA shows **Radio problem**. So you can deploy before the
  module arrives.
- **Retained `set` message:** refused, so a broker can't relight the fire after a restart.
- **Pi loses power, or the kernel hangs:** nothing can send off. The fire stays as it was
  until someone uses the real remote. Keep the real remote where you can get to it, since
  this Pi is going in the crawl space.

## Not built yet

- **Listening for the real remote.** Using it makes our state stale, and our next command
  undoes its change. This is step 8 of [notes.md](notes.md). GDO0 and GDO2 are wired for it.
- **REST.** The Pi service is MQTT only.
- **The thermostat bit.** Always 0, because that mode uses the remote's own sensor.

## Build and test

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -e 'pi[test]'
make pi-test                     # needs mosquitto on the PATH
docker build -t proflame2d pi    # the image is arm64 in CI; this builds for your machine
```

Merging to `main` pushes `ghcr.io/rileyschuit/proflame2-remote:sha-<7>`. The package is
private, so the Pi needs a classic PAT with only `read:packages`. To list tags:

```bash
gh api /user/packages/container/proflame2-remote/versions \
  --jq '.[:5][] | [.created_at, (.metadata.container.tags|join(","))] | @tsv'
```

## First test on the Pi

In this order. Parts A and B use a made-up serial that the fireplace should ignore, so every
failure case is checked before a real flame. Stay beside the fireplace anyway, with the real
remote in your hand and a working CO detector nearby: we haven't proved that it ignores them.

Keep these two open on a laptop:

```bash
mosquitto_sub -h <pi> -u homeassistant -P '<password>' -t 'home/fireplace/#' -v
rtl_433 -f 315M -R 207 -M level -F json     # with the RTL-SDR
```

### A. Radio and Home Assistant, test serial

1. On the Pi, `uname -m` says `aarch64`, and the GPIO header is free. Wire the CC1101 from
   [wiring.md](wiring.md#raspberry-pi).
2. Deploy with the serial set to `123456` and `proflame2_fireplace_auto_off_minutes=2`. With
   the AWX template, set the serial on the credential, because it wins over launch variables.
3. The log says `CC1101 found` and `MQTT connected`.
4. Connect HA ([home_assistant.md](home_assistant.md)). **Fireplace** appears, and **Radio
   problem** is off.
5. Turn **Power** on in HA. rtl_433 shows `id` 1193046 with `power` 1, and the fireplace does
   nothing. Turn it off: rtl_433 shows `power` 0 three times.

### B. Failure cases, test serial

Turn **Power** on before each one.

| Do this | Expect |
| --- | --- |
| Wait 2 minutes | Three offs, and HA shows it off. |
| Unplug the Pi's network, then wait 2 minutes | HA shows it unavailable. Three offs still go out on time. |
| `docker restart proflame2d-mosquitto` | It reconnects by itself. Nothing is sent, and the timer keeps its end time. |
| `docker restart proflame2d` | Three offs before it stops, and nothing when it starts. |
| `sudo reboot` | The same. |
| Pull the Pi's power, wait 3 minutes, plug it back in | **Nothing goes out while it's down.** Three offs once it's back and has the time. |
| Publish `{"power":true}` to `home/fireplace/set` with `-r` | Refused on `home/fireplace/error`. Clear it with an empty retained message. |

A Pi without a clock battery can start with an old time. The timer then runs longer than it
should after a power cut, though never more than one full timer.

### C. Real fire, real serial

1. Deploy with the real serial, still with 2 minutes. Send off first: nothing should happen.
2. Set **Flame** to 1, then turn **Power** on. It lights. Turn it off, and it goes out. If it
   doesn't, use the real remote and stop here.
3. Let the 2-minute timer put it out.
4. Light it and run `docker restart proflame2d`. It goes out.
5. Light it and pull the Pi's power. **It keeps burning**, so put it out with the real remote.
6. Turn it on and off 10 times with the Pi in its final place. Every one has to work. If any
   miss, move the antenna before trying `mid` power.
7. Try each flame level, the fan, the light and the front burner.
8. Deploy with the auto-off time you want to live with.

If the fireplace ignores the frames, work through step 4 of [notes.md](notes.md).
