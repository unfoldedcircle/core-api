# Held Buttons

‼️ The `press_and_hold` feature is new in Integration-API 0.22.0

This page describes what an integration driver receives when the user holds a button of a
[media-player](entity_media_player.md) or [remote](entity_remote.md) entity. It is the same for a physical button and
for a button on the touchscreen, and on every screen of the Remote.

- **Short press:** the button is released before a hold starts. The command is always sent **once, when the button is
  released**.
- **Held:** the button is held longer. What is sent depends on the command and on the `press_and_hold` feature of the
  entity.

See [timing](#timing) for when a hold starts and how often a request is repeated.

An entity without the feature gets a held button as repeated single presses. It can't tell them from a user who presses
the button quickly, and it doesn't know when the button is released. An entity with the feature gets the start, the
continuation and the end of the hold, and the driver decides what the hold means.

## What a driver receives

### Media-player entity

| Action                                                            | Without `press_and_hold`                                                             | With `press_and_hold`                                                                            |
|-------------------------------------------------------------------|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Short press, any command                                          | `volume_up` once, at the release                                                     | `volume_up` once, at the release                                                                 |
| Held, repeating command                                           | `volume_up` repeatedly, skipped while the previous command has not been acknowledged | `volume_up {"press": true}` repeatedly, then `stop_send {"command": "volume_up"}` at the release |
| Held, [single-press command](#single-press-commands)              | `home` once, at the release                                                          | `home {"press": true}` repeatedly, then `stop_send {"command": "home"}` at the release           |
| Held, [power command](#power-commands) or command with parameters | once, at the release                                                                 | once, at the release                                                                             |

- The commands never have a `repeat` parameter.
- [Simple commands](entity_media_player.md#simple-commands) are sent the same way, with their name as `cmd_id` and in the
  `command` parameter of `stop_send`.

### Remote entity

| Action                                                                              | Without `press_and_hold`                                    | With `press_and_hold`                                                                                                                |
|-------------------------------------------------------------------------------------|-------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Short press, any command                                                            | `send_cmd {"command": "VOLUME_UP"}` once, at the release    | `send_cmd {"command": "VOLUME_UP"}` once, at the release                                                                             |
| Held, repeating command                                                             | `send_cmd {"command": "VOLUME_UP", "repeat": 4}` repeatedly | `send_cmd {"command": "VOLUME_UP", "repeat": 4, "press": true}` repeatedly, then `stop_send {"command": "VOLUME_UP"}` at the release |
| Held, [single-press command](#single-press-commands)                                | `send_cmd {"command": "HOME"}` once, at the release         | `send_cmd {"command": "HOME", "repeat": 4, "press": true}` repeatedly, then `stop_send {"command": "HOME"}` at the release           |
| Held, [power command](#power-commands), sequence or command with its own parameters | once, at the release                                        | once, at the release                                                                                                                 |

- The `repeat` parameter of a held button is always sent. A driver with the `press_and_hold` feature can ignore it.
- The repeats of a remote entity don't wait for the acknowledgement of the previous command.

### Exceptions

- A physical button that also has a long-press command assigned is never held: a short press sends the short-press
  command, a long press sends the long-press command, each once.
- The POWER button is never held, whatever command it is assigned to.
- Commands of activity sequences and macros are sent as configured. They never have the `press` parameter.

## Timing

The Remote decides when a hold starts and how often the request is repeated. Currently, a hold starts after about 600
ms, and the request is repeated about every 150 ms.

‼️ **These values are not part of the API and will change**, for example with a firmware version, a Remote model or a
user setting. For orientation: common key repeat intervals range from about 30 ms on desktop systems to 150 ms on
remote controls.

- Don't rely on a specific interval, and don't expect it to be constant.
- **With `press_and_hold`:** the requests only confirm that the button is still held. Don't derive a speed, a step
  size or a duration from their number. Use the time since the first request instead.
- **Without `press_and_hold`:** every repeat is one more press, so the speed of a held button depends on the interval.
  Add the feature if the device needs a constant speed.

## Power commands

A power command is always sent once, with and without the `press_and_hold` feature:

- the commands `on`, `off` and `toggle`
- commands with `POWER` in their name

If a device has a dedicated function for a long press of its power button, offer it as a command of its own, for example
`POWER_LONG`.

## Single-press commands

Without the `press_and_hold` feature, every repeat is one more press of the button. This makes no sense for commands that
toggle, open or select something, and can trigger another function of the device. A quick second press of the home button
opens the app switcher on some streaming devices, for example.

These commands are therefore sent only once **if the entity does not have the `press_and_hold` feature**. The name decides,
for a command of the media-player features as well as for a simple command. Upper and lower case don't matter.

| Name        | Commands                                                                                                                                                         |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Contains    | `MUTE`, `TOGGLE`                                                                                                                                                 |
| Starts with | `APP_`, `INPUT_`, `MODE_`, `DIGIT_`                                                                                                                              |
| Ends with   | `_LONG`                                                                                                                                                          |
| Playback    | `PLAY_PAUSE`, `PLAY`, `PAUSE`, `STOP`, `NEXT`, `PREVIOUS`, `RECORD`, `MY_RECORDINGS`, `LIVE`, `EJECT`, `OPEN_CLOSE`, `AUDIO_TRACK`, `SUBTITLE`, `CLEAR_PLAYLIST` |
| Navigation  | `CURSOR_ENTER`, `ENTER`, `OK`, `SELECT`, `HOME`, `BACK`, `EXIT`, `MENU`, `CONTEXT_MENU`, `GUIDE`, `INFO`, `SETTINGS`                                             |
| Colors      | `FUNCTION_RED`, `FUNCTION_GREEN`, `FUNCTION_YELLOW`, `FUNCTION_BLUE`, `RED`, `GREEN`, `YELLOW`, `BLUE`                                                           |
| Groups      | `JOIN`, `UNJOIN`, `SET_GROUP`, `TRANSFER_PLAYBACK`                                                                                                               |

All other commands without parameters repeat, for example `volume_up`, `cursor_left`, `channel_down`, `fast_forward`,
`rewind`, and every simple command with another name.

🧑‍💻 Integration driver developers:

- Use the names above for the functions of your device, so that a held button is not sent repeatedly.
- If the device has a function for a long press, and the entity doesn't have the `press_and_hold` feature, offer the
  function as a command of its own, for example `HOME_LONG`. The user can assign it to the long press of a button.

## Implementing press-and-hold

Add the `press_and_hold` feature to the entity to receive held buttons with the `press` parameter and the `stop_send`
command. See the message examples of the [media-player](entity_media_player.md#press-and-hold-command) and the
[remote](entity_remote.md#send-press-and-hold-command) entity.

- **Only the first request with `press: true` is a new button press.** All following requests for the same command only
  confirm that the button is still held. A driver that executes every request toggles the device several times a second
  if the user holds a mute button.
- The command is not sent without the `press` parameter before a hold.
- The driver decides what a held button does. This depends on the controlled device:
  - If the device supports key-down and key-up events, send key-down for the first request and key-up when the hold ends.
  - If the device has a dedicated long-press function for a command, trigger it instead of the normal command.
  - Otherwise, repeat the command at a rate which suits the device until the hold ends, or execute it only once.
- **MANDATORY stop conditions:** Integration drivers MUST immediately terminate a press-and-hold operation when:
  - the `stop_send` command is received
  - no follow-up request for the command is received within the timeout. Use 500 ms as the default and make it easy to
    change. A shorter timeout can end a hold too early if a request is delayed.
  - the WebSocket connection from the Remote is closed or interrupted
  - the standby event is received from the Remote
- Ignore parameters you don't know. Future versions can add more information to the request.
- Acknowledge all requests of a held button quickly. Waiting for the device can lead to timeouts in the user interface.

### Compatibility

- A driver without the feature never receives the `press` parameter or the `stop_send` command.
- A Remote with an older firmware does not know the feature and ignores it. A held button is then sent as repeated
  commands without the `press` parameter, and no `stop_send` is sent. A driver must therefore still handle commands
  without the `press` parameter.
- An older firmware may also repeat commands that are sent only once according to this page.

## Core-API

A client of the Core-API, for example a user interface, sends the same requests for every media-player and remote entity
of an integration, with or without the `press_and_hold` feature. The Remote removes what the driver doesn't support: the
`press` parameter is dropped, and `stop_send` is acknowledged without forwarding it.

| Request              | Media-player: `cmd_id` and `params`                            | Remote: `cmd_id` and `params`                                          |
|----------------------|----------------------------------------------------------------|------------------------------------------------------------------------|
| Single command       | `media_player.volume_up`                                       | `VOLUME_UP`, or `remote.send_cmd {"command": "VOLUME_UP"}`             |
| Repeat while held    | `media_player.volume_up {"press": true}`                       | `remote.send_cmd {"command": "VOLUME_UP", "repeat": 4, "press": true}` |
| Release after a hold | `media_player.stop_send {"command": "media_player.volume_up"}` | `remote.stop_send {"command": "VOLUME_UP"}`                            |

- The client decides which commands repeat. The Remote doesn't filter [single-press commands](#single-press-commands).
- `stop_send` is not a command a user can select: it is not listed in the commands of an entity.
- The remotes provided by the Remote itself:
  - **Infrared remotes** have the `send` feature and use `remote.send` instead of `remote.send_cmd`. A held command is
    sent as a continuous infrared signal until the release. This includes the single-press commands, but not the power
    commands.
  - **Bluetooth remotes** don't support press-and-hold yet. Every repeat is one key press, and `repeat` is ignored. Their
    commands are Bluetooth key names, for example `KEY_RETURN` or `CONSUMER_PLAY_PAUSE`. Only volume, channel, arrow and
    menu direction, page up and down, fast-forward, rewind and backspace keys repeat, all others are sent once.
