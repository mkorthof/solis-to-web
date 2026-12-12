# Service

Enable only one of the units; they start the same client and data files.

## venv (recommended)

Copy/paste to 'solis.service' file:

``` systemd
[Unit]
Description=Solis 2 Web
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=solis
WorkingDirectory=/opt/solis-to-web
ExecStart/opt/solis-to-web/.venv/bin/python main.py
Environment=PYTHONUNBUFFERED=1
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

(assumes install dir '/opt/solis-to-web')

Or, use example file [systemd/solis.service](../systemd/solis.service). Update `User`, `WorkingDirectory`, and `ExecStart` for your installation. 

Copy, install and enable service:

```sh
cp systemd/solis.service /etc/systemd/system/solis.service
sudo systemctl daemon-reload
sudo systemctl enable --now solis.service
```

Check status with `systemctl status solis.service` and view logs with `journalctl -u solis.service`.

## wrapper

To use the `run.sh` wrapper, edit [systemd/solis-wrapper.service](../systemd/solis-wrapper.service). Change `<YOUR-USER>` for your installation. The service file assumes 'uv' is installed in your home dir.

Copy, install and enable service (see above).

The wrapper writes application logs to `solis.log`.
