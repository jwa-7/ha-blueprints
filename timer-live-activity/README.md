# Timer as a Live Activity on iPhone

A Home Assistant automation blueprint that shows a [timer](https://www.home-assistant.io/integrations/timer/) on your iPhone's lock screen and in the Dynamic Island as a Live Activity. It runs while the timer runs: it starts, pauses, resumes and ends with it.

Start a timer for the tumble dryer, the washing machine or the oven, and your phone shows a countdown with a progress bar until it's done. You don't need one automation per payload; you pick a timer and your phones, and the blueprint sends the right notification for each state.

## What it shows

| Timer state | Below the title | Top right | Progress bar |
| --- | --- | --- | --- |
| Running | Live countdown | `⇥ 14:30`, the end time | Moves on its own as time passes |
| Paused | `Paused - 🕒 12:34`, the time left | `⏸` | Frozen at the paused position |
| Finished | `Done` | `⌛ 14:32`, `🏁 14:32` or `100%`, as you choose | Full |
| Cancelled | The card closes at once | | |

- **Alerts:** a start and the "Done" card alert like a normal notification. Pause, resume and time changes update the card. They aren't sent as silent updates, because iOS delays those.
- **Countdown:** the phone counts down by itself between updates, so the card stays accurate without Home Assistant sending anything while the timer runs.
- **After a finish:** the "Done" card stays for the minutes you choose, then closes. If you start the timer again meanwhile, the new countdown replaces it and isn't closed.
- **After a Home Assistant restart:** a running or paused timer is quietly sent again, and a card left over from an idle timer is closed.
- **Tapping the card:** opens the timer's dialog in the Home Assistant app, or a dashboard path you choose.

## Requirements

- **Home Assistant:** 2026.7 or later.
- **Home Assistant app:** on iOS 17.2 or later, with Live Activities turned on (Settings → Companion App → Live Activities).
- **Timer helper:** a timer in Home Assistant (Settings → Devices & services → Helpers → Create helper → Timer).

The payload is mostly also understood by the Android app on Android 16 (Live Updates), but the blueprint was written for and tested against iOS.

## Installation

1. Copy `timer-live-activity.yaml` into your Home Assistant config folder, at `config/blueprints/automation/<any folder name>/timer-live-activity.yaml`.
2. Go to **Developer tools → YAML** and select **Reload automations**, or restart Home Assistant.
3. Go to **Settings → Automations & scenes → Blueprints**. **Timer as a Live Activity on iPhone** should be in the list.

To update the blueprint later, replace the file and reload automations again. Automations made from it keep their settings.

## Setup

1. Open the blueprint and select **Create automation**.
2. Pick the **Timer** and one or more **Phones**.
3. Optionally, change the settings in the Look, Texts, Tap and Advanced sections (see below).
4. Save. Start the timer to see the Live Activity.

Create one automation per timer.

If you used a manual notify action for this timer before, turn that automation off. The blueprint uses the same tag by default (`activity_<timer name>`, e.g. `activity_tumble_dryer`), so the two would update the same card. If your manual action used another tag, enter it under **Advanced → Tag**.

## Options

### Look

- **Title:** the heading of the card. If empty, the timer's name is used. Keep it short.
- **Icon:** if empty, the timer's icon is used, or `mdi:timer-outline` if it has none.
- **Icon colour:** a hex colour such as `#FF9800`. If empty, the app's default blue is used.
- **Progress bar colour:** a hex colour. If empty, the bar takes the icon colour.
- **Icon colour when finished** and **Progress bar colour when finished:** colours for the "Done" card only, e.g. `#4CAF50` for green. If empty, the colours from while the timer runs are kept.
- **Progress bar direction:** increasing fills the bar as time passes; decreasing drains it, showing the time left.

### Texts

- **Show the end time:** shows `⇥ 14:30` top right while the timer runs.
- **Text when the timer starts:** the text of the alert when the timer starts, default `Ends at {end}`. `{end}` becomes the end time. While the countdown runs, iOS shows the countdown in its place.
- **Text while paused:** default `Paused - 🕒 {remaining}`. `{remaining}` becomes the time left.
- **Text when the timer finishes:** default `Done`.
- **Shown on the right when the timer finishes:** the finish time with an hourglass (`⌛ 14:32`), the finish time with a finish flag (`🏁 14:32`), or `100%`.
- **Minutes the "Done" card stays:** 0 closes the card as soon as the timer finishes.

### Tap

- **What opens on tap:** the timer's dialog (the default), or a path you enter.
- **Path to open:** used only with "A path I enter below". A path in Home Assistant such as `/lovelace/laundry`, or a full `https://` address. If empty, tapping opens the app's default view.

### Advanced

- **Tag:** identifies the Live Activity; every notification with the same tag updates the same card. If empty, `activity_` followed by the timer's name is used, e.g. `activity_tumble_dryer`. Use letters, numbers, `-` and `_` only, up to 64 characters; other characters become `_`. Give each timer its own tag, or two timers will share one card.

## Limitations

- **The bar's position after a resume or a time change** needs `timer_start`, a newer field of the Home Assistant app. The blueprint always sends it, but an app version that doesn't read it starts the bar again from the moment of the resume. It needs both of these:
  - an iOS app newer than 2026.12.0, which [added the field](https://github.com/home-assistant/iOS/pull/6369);
  - for notifications sent through Home Assistant's cloud push, a [change to the push server](https://github.com/home-assistant/mobile-apps-fcm-push/pull/401) that wasn't merged when this was written. Local push, when your phone is connected straight to Home Assistant, doesn't need it.
- **iOS ends a Live Activity after 8 hours at most**, so a longer timer won't stay on the lock screen until the end.
- **The Dynamic Island shows the countdown** top right while the timer runs, so the `⇥` end time appears on the lock screen only.
- **A timer finished early** shows the time you finished it, not the time it was planned to end.
- **Updates rely on push delivery.** iOS and Home Assistant's cloud push limit how many notifications a phone gets, and a push to a phone that's offline can arrive late or not at all. The blueprint sends one update per change and nothing in between, to stay well within those limits.

## Troubleshooting

- **Nothing appears:** check that Live Activities are on in the app's settings, and that the phone is selected in the automation. Open the automation's **Traces** to see whether it ran and what it sent.
- **The card doesn't react to a pause or resume:** open the trace for that event. If the automation ran and sent the update, the phone or push delivery held it back. Check that an old manual automation for the same timer is turned off.
- **The bar jumps back after a resume:** your app or push path doesn't use `timer_start` yet (see Limitations).
- **A second card appears instead of an update:** Home Assistant updates a card through a token the app reports for it. If it has no token for the tag, it starts a new card. That happens when the app couldn't report the token, for example because the phone had no connection to Home Assistant when the card started (away from home without a remote URL or Home Assistant Cloud). It also happens when the card was closed on the phone, or when an earlier message used another tag. Open the app with the card showing, so it can report the token, and check that no other automation sends to the same tag.

## Based on

This blueprint is adapted from [Show a running job on your phone's lock screen (Live Activity / Live Update)](https://otonomev.com/en/automations/live-activity-for-any-job/) by [OtonomEv](https://github.com/otonomev-com/otonomev-sablonlar), MIT licence.

The original handles any job: a timer, a washing machine, a vacuum or a charger. This version handles timers only and changes the following:

- It sends `timer_start`, `progress_bar_direction` and colours, so the bar can keep its place and match your colours.
- It reacts to timer events, so a cancelled timer closes the card instead of showing "Done", and a time change updates the countdown.
- It sends no routine updates. A timer only changes on its events, and the phone counts down by itself.
- Pause, resume and time changes aren't silent, because iOS delays silent Live Activity updates.
- It shows the end time, paused time and finish time in the places iOS displays them. iOS hides the message line while a countdown runs, so text put there isn't visible.
- It adds options for texts, colours when finished and the symbol on the "Done" card.

## AI disclosure

This blueprint and this README were written with the help of an AI model, Claude by Anthropic, used through Claude Code, at the request of and under review by the repository's owner. The AI read the reference blueprint and the source code of the Home Assistant app, the push server and the timer integration to find which fields are supported. The AI could not test the blueprint on an iPhone; testing on a real phone is done by the repository's owner.

## Licence

MIT licence. This blueprint is a modified version of the original by OtonomEv, which is under the MIT licence below.

```
MIT License

Copyright (c) 2026 OtonomEv

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
