# @fallstack/ops

## Description

The container that starts and stops the FallStack stack according to the season.

- Reads the phase dates from `season.json` and works out the current phase.
- Compares the running resources with the ones that phase needs, through the Coolify API, and starts or stops only the difference. Running it again changes nothing.
- Runs the reconcile script daily as a Coolify scheduled task, and reports the result to a team channel.
- Setting `MAINTENANCE_UNTIL` keeps the stack up until that date.
- Holds the Coolify API token. It has no public domain and is not reachable from outside.

Built with a small Alpine image with `curl` and `jq`, and a shell script.

## Contributing

See the [root README](../../README.md) and [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Project status

Scaffold only. The script, the image and the deploy setup arrive with this app.
