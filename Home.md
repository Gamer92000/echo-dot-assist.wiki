# echo-dot-assist

**An old Amazon Echo as a Home Assistant voice satellite that never talks to Amazon.** This wiki is the guide: how to
use your Echo, every setting, what to do when something does not work, and why some things work the way they do.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Gamer92000/echo-dot-assist/raw/main/docs/img/overview-dark.svg">
  <img alt="Inside the Echo, Amazon's microphones, audio front end and wake word engine stay. hassmic replaces the Alexa client and talks to Home Assistant, Music Assistant and Bluetooth devices. A firewall keeps the Amazon cloud out." src="https://github.com/Gamer92000/echo-dot-assist/raw/main/docs/img/overview-light.svg">
</picture>

## New here?

1. [Getting started](Getting-started): what this is, what you need, your first request.
2. [Talking to your Echo](Talking-to-your-Echo): how a request works, and the one setting we recommend.
3. [Settings page](Settings-page): the Echo's own web page, where most settings live.

Unfamiliar word? [Words used here](Words-used-here). Quick answers: [FAQ](FAQ).

## Using your Echo

| | |
|---|---|
| [Talking to your Echo](Talking-to-your-Echo) | the wake sound, when a request ends, "Alexa, stop" |
| [Wake words](Wake-words) | Amazon's words, microWakeWord, Home Assistant's, two at once, your language |
| [Timers](Timers) | ringing, stopping, the timer sound, timers in Home Assistant |
| [Several Echos](Several-Echos) | only the nearest one answers |
| [Buttons](Buttons) and [Light ring](Light-ring) | what they do, and using them in automations |
| [Sounds](Sounds) | the Echo's sounds, your own, sound packs |
| [Music and volume](Music-and-volume) | Music Assistant, phones over Bluetooth, volumes, the equalizer |
| [Drop In](Drop-In) and [Phone calls](Phone-calls) | calls between Echos, and your phone's calls on the Echo |
| [Echo Show](Echo-Show) | the screen, music on it, Kiosk Satellite |
| [In Home Assistant](In-Home-Assistant) and [Sensors](Sensors) | every entity the Echo gives Home Assistant |
| [Thread and Zigbee](Thread-and-Zigbee) | the Echo 4's radio |
| [Plugins](Plugins) | programs by others, in a sandbox |

## Looking after it

| | |
|---|---|
| [Install and setup](Install-and-setup) | the guided setup, the unlock, a rooted Echo |
| [Setting up from a phone](Setting-up-from-a-phone) | Wi-Fi from the Home Assistant app |
| [Network and Wi-Fi](Network-and-Wi-Fi) | joining, switching networks, a fixed address |
| [Updates](Updates) | online updates, pushing from your PC, where software comes from |
| [Reset and undo](Reset-and-undo) | factory reset, uninstall, back to Alexa |
| [Advanced](Advanced) | `hassmic.conf`, adb over Wi-Fi, ESPHome or Wyoming |

## Something does not work

Start at **[Troubleshooting](Troubleshooting)**: what you see, and where it is answered. The log says what the
Echo did: [Reading the log](Reading-the-log). Still stuck: [Getting help](Getting-help).

**Why does speech-to-text sometimes get a piece of the wake word?**
[The start of a request after the wake word](Wake-word-end) explains it, and what to do about it.

## Elsewhere

- **Installing a model** step by step: its page, from [Supported Echos](https://github.com/Gamer92000/echo-dot-assist/blob/main/README.md#supported-echos).
- **Unlocking the Echo** is, for most models, R0rt1z2's work: the model's XDA thread is the place for it, linked from
  its page. The Echo Dot 5, Dot 4 and Echo 4 are rooted with gamer-firebreak instead (their pages).
- **What changed**: [the changelog](https://github.com/Gamer92000/echo-dot-assist/blob/main/CHANGELOG.md). **How it is secured**: [security](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/SECURITY.md).
