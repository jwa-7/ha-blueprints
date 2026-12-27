# Home Assistant blueprints

A collection of [Home Assistant](https://www.home-assistant.io/) blueprints. Each blueprint has its own folder with the blueprint file and a README explaining what it does, how to set it up and what it's based on.

## Overview

| Blueprint | Type | What it does | Requirements |
| --- | --- | --- | --- |
| [Timer as a Live Activity on iPhone](timer-live-activity/) | Automation | Shows a timer on the iPhone's lock screen and in the Dynamic Island as a Live Activity, with a countdown and a progress bar. It follows the timer through start, pause, resume, finish and cancel. | Home Assistant 2026.7+, Home Assistant app on iOS 17.2+ |

## Installation

1. Copy the blueprint's `.yaml` file into `config/blueprints/<type>/<any folder name>/` in your Home Assistant config folder. For an automation blueprint, `<type>` is `automation`.
2. Go to **Developer tools → YAML** and select **Reload automations** (or restart Home Assistant).
3. Create an automation from it under **Settings → Automations & scenes → Blueprints**.

The blueprint's own README has the details.

## AI disclosure

The blueprints and documentation in this repository were written with the help of AI tools. A person directed the work, reviewed the results and tested the blueprints in their own Home Assistant setup. Review a blueprint before you use it, and report any problems you find.

## Licence

Each blueprint states its licence and what it's based on in its own README.
