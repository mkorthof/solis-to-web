# Solis 2 Web

*Gets Solis Inverter data and stores it as web pages, including graphs*

Tested with [Solis 4G Mini Inverter](https://www.solisinverters.au/product_detail/Solis-mini-(700-3600)-4G)

View [Screenshot](screenshot.png)

- Uses [MQTT](https://mqtt.org), subscribes to inverters 'update' topic and gets messages with [Paho](https://eclipse.dev/paho)
- Messages are stored as json files
- Creates index.html showing yield, power, etc graphs with [Plotly](https://plotly.com/python)
- SolisCloud not needed, data stays local 

## Requirements

A Solis Data Logger stick ([Solis-S2-WL-ST](https://www.solisinverters.com/global/accessories9/S2_WL_ST_gl.html)), a [MQTT broker](https://mqtt.org) (Eclipse [Mosquitto](https://mosquitto.org)) and optionally a web server.

Make sure the Data Stick is inserted in the Inverter and can connect to the MQTT broker (Mosquitto).

Goto webadmin page of Data Logger stick:

- Set MQTT Broker under to "Advanced > Mqtt Settings"
- Check "Status > Remote Server Information", it should say "Connected"
- Also get your "**Device serial number**"

## Configuration

If config\.py does not exist yet, first copy defaults from config.py.dist to config\.py.

Edit config\.py:

- set `BROKER_HOST`
- (optional) set auth with `BROKER_USERNAME` and `BROKER_PASSWORD` or remove both to disable
- change `TOPIC` to your **device serial number**
- (optional) change `TS_OFFSET` to match your timezone, if needed

*NOTE: Environment variables will overwrite config settings*

## Database

By default a sqlite db is created called 'solis.db'.

To optionally import any existing json files you may already have into database, run: `uv run main.py --import-db`

To manually create db: `uv run main.py --create-db` (or copy database/solis.dist.db)

## Update

Remember to check for config changes after updating (see [commits](https://github.com/mkorthof/solis-to-web/commits/master/)).

To convert old version (2026) `YYYYmmdd_MMHHSS_solis.json` files to new path and filename `YYYY/mm/d/timestamp.json`, run `uv run main.py --convert-files`

## Running

Either use uv, systemd or docker.

Output html and json files are stored in 'htdocs' dir (optionally use e.g. NGINX to serve).

Size of json files and database will be about 300MB per year.

## uv

If you do not have uv, check [installation](https://docs.astral.sh/uv/getting-started/installation). It will take care of dependencies (e.g. Paho and Plotly modules).

To start in background and log to solis.log using wrapper script: `./run.sh start`

Or, run uv manually in foreground: `uv run main.py`

## systemd

Use unit file from 'systemd' dir.

See [docs/Service.md](docs/Service.md)

## docker

Run latest image from GitHub:

`docker run --volume "$PWD/config.py:/app/config.py" --volume "$PWD/web:/app/web"  ghcr.io/mkorthof/solis-mqtt-to-web:latest`

For details, see [docs/Docker.md](docs/Docker.md)
