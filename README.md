# IronsBot Unraid Templates

This repository only contains Unraid Community Applications metadata and Docker templates for IronsBot.

Main project:

- https://github.com/Murmansk-SeerWorkshop/IronsBot

Docker image:

- `murmansk5000/ironsbot:latest`

Template:

- `templates/ironsbot.xml`

Runtime behavior is configured by mounting a directory to `/config` and setting `APP_CONFIG_PATH=/config/ironsbot.toml`. See the main project README for the full configuration guide.
