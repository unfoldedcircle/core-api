# Media Player Entity

<!-- TOC -->
* [Features](#features)
  * [Attributes](#attributes)
  * [States](#states)
  * [Device Classes](#device-classes)
  * [Options](#options)
* [Integration API](#integration-api)
  * [Commands](#commands)
  * [Simple Commands](#simple-commands)
    * [Command Name Patterns](#command-name-patterns)
  * [Media Browsing](#media-browsing)
    * [Browse Response](#browse-response)
    * [Home Assistant Integration Example](#home-assistant-integration-example-with-spotify-media-player)
  * [Media Searching](#media-searching)
    * [Search Response](#search-response)
    * [Example](#example)
  * [Media Playback](#media-playback)
    * [Media Play Action](#media-play-action)
  * [Events](#events)
    * [Media Content Types](#media-content-types)
    * [Media Classes](#media-classes)
    * [Media images](#media-images)
  * [Command examples](#command-examples)
    * [on](#on)
    * [play_pause](#play_pause)
    * [volume](#volume)
    * [seek](#seek)
    * [repeat](#repeat)
    * [shuffle](#shuffle)
    * [select_sound_mode](#select_sound_mode)
    * [Custom simple command](#custom-simple-command)
  * [Event examples](#event-examples)
    * [State change event](#state-change-event)
* [Open issues and missing features](#open-issues-and-missing-features)
<!-- TOC -->

---

A media player entity controls playback of media on a device. This could be an online music streaming service, a TV,
a stereo, or a video player. 

## Features

Media-player features define the capabilities of the controlled device. For example, the `dpad` feature will enable the
four directional commands and the enter command. Furthermore, certain features control the appearance and functionality
of the media-player UI on the Remote Two.

| Name                    | R | W | Description                                                                     |
|-------------------------|---|---|---------------------------------------------------------------------------------|
| on_off                  | ✅ | ✅ | The media player can be switched on and off.                                    |
| toggle                  | ❌ | ✅ | The media player's power state can be toggled.                                  |
| volume                  | ✅ | ✅ | The volume level can be set to a specific level.                                |
| volume_up_down          | ❌ | ✅ | The volume can be adjusted up (louder) and down.                                |
| mute_toggle             | ❌ | ✅ | The mute state can be toggled.                                                  |
| mute                    | ✅ | ✅ | The volume can be muted.                                                        |
| unmute                  | ✅ | ✅ | The volume can be un-muted.                                                     |
| play_pause              | ❌ | ✅ | The player supports starting and pausing media playback.                        |
| stop                    | ❌ | ✅ | The player supports stopping media playback.                                    |
| next                    | ❌ | ✅ | The player supports skipping to the next track.                                 |
| previous                | ❌ | ✅ | The player supports returning to the previous track.                            |
| fast_forward            | ❌ | ✅ | The player supports fast-forwarding the current track.                          |
| rewind                  | ❌ | ✅ | The player supports rewinding the current track.                                |
| repeat                  | ✅ | ✅ | The current track or playlist can be repeated.                                  |
| shuffle                 | ✅ | ✅ | The player supports random playback / shuffling the current playlist.           |
| seek                    | ❌ | ✅ | The player supports seeking the playback position.                              |
| media_duration          | ✅ | ❌ | The player announces the duration of the current media being played.            |
| media_position          | ✅ | ❌ | The player announces the current position of the media being played.            |
| media_title             | ✅ | ❌ | The player announces the media title.                                           |
| media_artist            | ✅ | ❌ | The player announces the media artist.                                          |
| media_album             | ✅ | ❌ | The player announces the media album if music is being played.                  |
| media_image_url         | ✅ | ❌ | The player provides an image url of the media being played.                     |
| media_type              | ✅ | ❌ | The player announces the content type of media being played.                    |
| dpad                    | ❌ | ✅ | Directional pad navigation, provides up / down / left / right / enter commands. |
| numpad                  | ❌ | ✅ | Number pad, provides digit_0, .. , digit_9 commands.                            |
| home                    | ❌ | ✅ | Home navigation support with home & back commands.                              |
| menu                    | ❌ | ✅ | Menu navigation support with menu & back commands.                              |
| context_menu            | ❌ | ✅ | Context menu (for example right clicking or long pressing an item).             |
| guide                   | ❌ | ✅ | Program guide support with guide & back commands.                               |
| info                    | ❌ | ✅ | Information popup / menu support with info & back commands.                     |
| color_buttons           | ❌ | ✅ | Color button support for red / green / yellow / blue function commands.         |
| channel_switcher        | ❌ | ✅ | Channel zapping support with channel up and down commands.                      |
| select_source           | ✅ | ✅ | Media playback sources or inputs can be selected.                               |
| select_sound_mode       | ✅ | ✅ | Sound modes can be selected, e.g. stereo or surround.                           |
| eject                   | ❌ | ✅ | The media can be ejected, e.g. a slot-in CD or USB stick.                       |
| open_close              | ❌ | ✅ | The player supports opening and closing, e.g. a disc tray.                      |
| audio_track             | ❌ | ✅ | The player supports selecting or switching the audio track.                     |
| subtitle                | ❌ | ✅ | The player supports selecting or switching subtitles.                           |
| record                  | ❌ | ✅ | The player has recording capabilities with record, my_recordings, live commands |
| settings                | ❌ | ✅ | The player supports a settings menu.                                            |
| press_and_hold          | ❌ | ✅ | A held button is sent in the [press-and-hold mode](#press-and-hold-mode).       |
| play_media              | ❌ | ✅ | The player supports playing a specific media item.                              |
| play_media_action       | ❌ | ✅ | The player supports the play_media action parameter to either play or enqueue.  |
| clear_playlist          | ❌ | ✅ | The player allows clearing the active playlist.                                 |
| browse_media            | ❌ | ✅ | The player supports browsing media containers.                                  |
| search_media            | ❌ | ✅ | The player supports searching for media items.                                  |
| search_media_classes    | ✅ | ❌ | The player provides a list of media classes as filter for searches.             |
| 🚧 search_media_filters | ✅ | ❌ | The player provides a list of input filters to limit searches.                  |

- R: readable 
  - ✅ Feature has a readable attribute to retrieve the current or available values.
  - ❌ Feature value(s) cannot be read.
- W: writeable
  - ✅ Feature has one or multiple commands to trigger an action or set a value. 
  - ❌ No corresponding command(s), only the current value(s) of the feature can be read. 

🚧 Planned features are: playlist handling.

🧑‍💻 Integration driver developers:
- If certain features or commands are missing for your device, they can be defined with ["simple commands"](#simple-commands).
- If a feature doesn't fully match your device, for example, it only has a `record` function but no `my_recordings` or
  `live` functions, then the desired command(s) should also be defined as a ["simple command"](#simple-commands).
  - For the command name use the corresponding `cmd_id` in uppercase to keep any command related automations.  
    (This would be `RECORD` for the record-only feature example).

### Attributes

Entity attributes are enabled by features and hold the current value of a feature or provide available options.
Multiple features can act on the same attribute.

| Attribute                 | Features                   | Type    | Values                                  | Description                                                                                    |
|---------------------------|----------------------------|---------|-----------------------------------------|------------------------------------------------------------------------------------------------|
| state                     | on_off                     | enum    | [States](#states)                       | State of the media player, influenced by the play and power commands.                          |
|                           | toggle                     |         |                                         |                                                                                                |
|                           | play_pause, stop           |         |                                         |                                                                                                |
| volume                    | volume                     | number  | 0..100                                  | Current volume level.                                                                          |
|                           | volume_up_down             |         |                                         |                                                                                                |
| muted                     | mute_toggle                | boolean |                                         | Flag if the volume is muted.                                                                   |
|                           | mute, unmute               |         |                                         |                                                                                                |
| media_duration            | media_duration             | number  |                                         | Media duration in seconds.                                                                     |
| media_position            | media_position             | number  |                                         | Current media position in seconds.                                                             |
|                           | play_pause, stop           |         |                                         |                                                                                                |
|                           | fast_forward, rewind, seek |         |                                         |                                                                                                |
| media_position_updated_at | media_position             | string  | date-time (ISO 8601, UTC)               | Time at which `media_position` was valid. See [media position](#media-position).               |
| media_id                  | media_type                 | string  |                                         | The content ID of media being played.                                                          |
| media_type                | media_type                 | string  | [Media type](#media-content-types)      | The content type of media being played.                                                        |
| media_image_url           | media_image_url            | string  |                                         | URL to retrieve the album art or an image representing what's being played.                    |
|                           | play_pause                 |         |                                         |                                                                                                |
|                           | next, previous             |         |                                         |                                                                                                |
| media_title               | media_title                | string  |                                         | Currently playing media information.                                                           |
|                           | play_pause                 |         |                                         |                                                                                                |
|                           | next, previous             |         |                                         |                                                                                                |
| media_artist              | media_artist               | string  |                                         | Currently playing media information.                                                           |
|                           | play_pause                 |         |                                         |                                                                                                |
|                           | next, previous             |         |                                         |                                                                                                |
| media_album               | media_album                | string  |                                         | Currently playing media information.                                                           |
|                           | play_pause                 |         |                                         |                                                                                                |
|                           | next, previous             |         |                                         |                                                                                                |
| media_playlist            | play_pause                 | string  |                                         | Title of Playlist currently playing.                                                           |
|                           | next, previous             |         |                                         |                                                                                                |
| repeat                    | repeat                     | enum    | `OFF`, `ALL`, `ONE`                     | Current repeat mode.                                                                           |
| shuffle                   | shuffle                    | boolean |                                         | Shuffle mode on or off.                                                                        |
| source                    | select_source              | string  |                                         | Currently selected media or input source.                                                      |
| source_list               | select_source              | list    | _text items_                            | Available media or input sources.                                                              |
| sound_mode                | select_sound_mode          | string  |                                         | Currently selected sound mode.                                                                 |
| sound_mode_list           | select_sound_mode          | list    | _text items_                            | Available sound modes.                                                                         |
| play_media_action         | play_media_action          | list    | [Media Play Action](#media-play-action) | Supported media play actions.                                                                  |
| search_media_classes      | search_media_classes       | list    | [Media Classes](#media-classes)         | List of media classes to use as a filter for `search_media`. Custom classes should be avoided. |
| 🚧 search_media_filters   | search_media_filters       | list    |                                         |                                                                                                |

#### Media position

`media_position` is a snapshot: the position in seconds at one point in time. A driver does not have to send it every
second. While the player is in state `PLAYING`, a client advances the shown position by itself, and stops doing so in
every other state.

`media_position_updated_at` is the time at which that snapshot was taken. With it, a client also shows the right
position when it receives the snapshot late: after the Remote wakes up from standby, after a reconnect, or when the
user interface is started in the middle of a track.

The attribute has a different clock on each side of the Remote:

| API             | Clock                             | Presence                                       |
|-----------------|-----------------------------------|------------------------------------------------|
| Integration-API | The host the driver is running on | Optional                                       |
| Core-API        | The Remote                        | Always, when the entity has a `media_position` |

This applies to configured entities. The list of a driver's available entities returns the attributes as the driver
sent them.

The Remote converts the value: the timestamp of a driver running on the Remote is kept, the timestamp of an external
driver is converted with the clock difference the Remote learns from that driver's `entity_change` events, and a
position without a timestamp gets the time of its arrival. A timestamp which is not a date-time, or which lies after
its arrival, is replaced by the arrival time. The value a Core-API client reads can therefore differ from the value
the driver sent.

##### Integration drivers

- Format: [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) date-time in UTC, preferably with milliseconds, for
  example `2025-03-18T07:30:00.000Z`. A UTC offset (`+00:00`) is accepted. A value without a time zone is read as UTC.
- Use the system clock of the host the driver is running on. If the device or service behind the driver reports the
  time of its position on its own clock, don't forward that value: convert it to the driver's clock, for example by
  subtracting the age of the position from the current time.
- Set it to the time the position was read from the device, not to the time the event is sent, if the two differ.
- Always send `media_position` and `media_position_updated_at` together, in the same `entity_change` event and in the
  `entity_states` response. A new position with the previous timestamp is treated as a position without a timestamp.
- Only change the timestamp when the position was read again. Don't refresh it when another attribute changes, for
  example the volume: the position would be shown too far back.
- Don't repeat a position which was not read again in an `entity_change` event without its timestamp: the Remote
  takes it as a new position, valid at its arrival. The `entity_states` response may repeat it.
- Send a new pair whenever the position no longer follows from the last one: when playback starts, pauses or resumes,
  after a seek, fast-forward or rewind, when a new media item starts, even if the position is `0` again, and when
  buffering ends. During continuous playback, further updates are optional. An update every 10 to 60 seconds corrects
  drift between the player and the Remote; faster updates only cost energy.
- Send the playback state in the same event as the pair if both changed.
- Keep the clock of the driver's host synchronized (NTP). The Remote corrects a constant difference of an external
  driver's clock, but a clock that jumps makes the shown position jump.
- Omit the attribute if the time of the position is not known. The Remote then uses the arrival time. Don't send an
  estimated timestamp.

##### Core-API clients

- Format: RFC 3339 date-time in UTC with milliseconds, for example `2025-03-18T07:30:00.000Z`.
- The current position is `media_position + (now - media_position_updated_at)` while the state is `PLAYING`, limited
  to `0..media_duration`, where `now` is the Remote's clock. In every other state it is `media_position`.
- A client running on the Remote can use the system clock. A client on another host, for example a web browser, has
  a clock of its own: it should take the time a position arrived as "now" for that position, treat a timestamp in the
  future as "now", and count on its own monotonic clock from there.

### States

The entity `state` attribute holds the following values:

| Value     | Description                                             |
|-----------|---------------------------------------------------------|
| ON        | The media player is switched on                         |
| OFF       | The media player is switched off                        |
| PLAYING   | The media player is playing something                   |
| PAUSED    | The media player is paused                              |
| STANDBY   | The device is in low power state and accepting commands |
| BUFFERING | The media player is buffering to start playback         |

See also [common entity states](README.md#states).

### Device Classes

Optional: the media player can be classified what kind of device it represents. This can be used by the UI to represent
the media player with a different icon, behaviour etc.

| Name          | Description                                            |
|---------------|--------------------------------------------------------|
| receiver      | Audio-video receiver.                                  |
| set_top_box   | Set-top box for multichannel video and media playback. |
| speaker       | Smart speakers or stereo device.                       |
| streaming_box | Device for media streaming services.                   |
| tv            | Television device.                                     |

### Options

Optional features of the media-player entity.

| Name              | Type      | Values | Default     | Description                                                                                                                                                                                                                                                                                                           |
|-------------------|-----------|------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| simple_commands   | array     | string(60) | []          | Additional commands the media-player supports, which are not covered in the feature list. See [simple commands](#simple-commands).<br/>Example: `["EXIT", "THUMBS_UP", "THUMBS_DOWN"]`                                                                                                                                |
| volume_steps      | number    | 2..100 | 100         | Number of available volume steps for the set volume command and UI controls.<br/>Examples: 100 = any value between 0..100, 50 = only odd numbers, 3 = \[33, 67, 100] etc. Value 0 = mute.<br/>Note: if the integration receives an "unexpected" number it is required to round up or down to the next matching value. |
| stable_id_support | bit field | 0..15  | 5 (bit 0+2) | Stable media-ID support in the `browse` and `search` commands. Default if missing: `5` (Bit 0 and 2) - `browse` and `search` always return stable IDs.                                                                                                                                                                |

#### stable_id_support

The numeric `stable_id_support` value is a bit field that defines which stable IDs are supported by the integration:

- Bit 0: `browse` always returns stable ids.
- Bit 1: `browse` supports stable ids with the `stable_ids` parameter.
- Bit 2: `search` always returns stable ids.
- Bit 3: `search` returns stable ids with the `stable_ids` parameter.

Using the `stable_ids` parameter for `browse` and `search` might incur a runtime cost and should only be used where
stable ids are persisted, like in the `play_media` command.

## Integration API

### Commands

The integration driver has to implement a handler for the `entity_command` message to process the following command
requests in `msg_data.cmd_id`.

| cmd_id            | Parameters           | Description                                                                                                                                            |
|-------------------|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| on                | -                    | Switch on media player.                                                                                                                                |
| off               | -                    | Switch off media player.                                                                                                                               |
| toggle            | -                    | Toggle the current power state, either from on -> off or from off -> on.                                                                               |
| play_pause        | -                    | Toggle play / pause.                                                                                                                                   |
| stop              | -                    | Stop playback.                                                                                                                                         |
| previous          | -                    | Go back to previous track.                                                                                                                             |
| next              | -                    | Skip to next track.                                                                                                                                    |
| fast_forward      | -                    | Fast forward current track.                                                                                                                            |
| rewind            | -                    | Rewind current track.                                                                                                                                  |
| seek              | media_position       | Seek to given position in current track. Position is given in seconds.                                                                                 |
| volume            | volume               | Set volume to given level.                                                                                                                             |
| volume_up         | -                    | Increase volume.                                                                                                                                       |
| volume_down       | -                    | Decrease volume.                                                                                                                                       |
| mute_toggle       | -                    | Toggle mute state.                                                                                                                                     |
| mute              | -                    | Mute volume.                                                                                                                                           |
| unmute            | -                    | Unmute volume.                                                                                                                                         |
| repeat            | repeat               | Repeat track or playlist.                                                                                                                              |
| shuffle           | shuffle              | Shuffle playlist or start random playback.                                                                                                             |
| channel_up        | -                    | Channel up.                                                                                                                                            |
| channel_down      | -                    | Channel down.                                                                                                                                          |
| cursor_up         | -                    | Directional pad up.                                                                                                                                    |
| cursor_down       | -                    | Directional pad down.                                                                                                                                  |
| cursor_left       | -                    | Directional pad left.                                                                                                                                  |
| cursor_right      | -                    | Directional pad right.                                                                                                                                 |
| cursor_enter      | -                    | Directional pad enter.                                                                                                                                 |
| digit_0 - digit_9 | -                    | Number pad digits 0..9.                                                                                                                                |
| function_red      | -                    | Function red.                                                                                                                                          |
| function_green    | -                    | Function green.                                                                                                                                        |
| function_yellow   | -                    | Function yellow.                                                                                                                                       |
| function_blue     | -                    | Function blue.                                                                                                                                         |
| home              | -                    | Home menu                                                                                                                                              |
| menu              | -                    | Menu                                                                                                                                                   |
| context_menu      | -                    | Context menu                                                                                                                                           |
| guide             | -                    | Program guide menu.                                                                                                                                    |
| info              | -                    | Information menu / what's playing.                                                                                                                     |
| back              | -                    | Back / exit function for menu navigation (to exit menu, guide, info).                                                                                  |
| select_source     | source               | Select an input source from the available sources.                                                                                                     |
| select_sound_mode | mode                 | Select a sound mode from the available modes.                                                                                                          |
| record            | -                    | Start, stop or open recording menu (device dependant).                                                                                                 |
| my_recordings     | -                    | Open recordings.                                                                                                                                       |
| live              | -                    | Switch to live view.                                                                                                                                   |
| eject             | -                    | Eject media.                                                                                                                                           |
| open_close        | -                    | Open or close.                                                                                                                                         |
| audio_track       | -                    | Switch or select audio track.                                                                                                                          |
| subtitle          | -                    | Switch or select subtitle.                                                                                                                             |
| settings          | -                    | Settings menu                                                                                                                                          |
| play_media        | media_id, media_type | Play or enqueue a media item.                                                                                                                          |
|                   | action               | Optional `MediaPlayAction` enum if feature `play_media_action` is supported. Play now, next or enqueue.                                                |
| clear_playlist    | -                    | Removes all items from the playback queue. Current playback behaviour is integration-dependent (keep playing the current item or clearing everything). |
| stop_send         | command              | Stop an active press-and-hold command: `cmd_id` or simple command of the released button. Requires feature `press_and_hold`.                           |

With the `press_and_hold` feature, commands may have the additional `press` parameter.
See [press-and-hold mode](#press-and-hold-mode).

### Simple Commands

Additional commands can be enabled with the `simple_commands` option. A device exposing a media-player entity can
support all additional device commands, not covered with the standard features, as so-called "simple commands."
These commands are comparable with the infrared remote-entity commands, where keys trigger an action on the device:

- The command is fully defined by its name and doesn't have any further arguments or related attributes.
- Command names must be upper case and may not contain spaces.
  - The upper case restriction makes them distinguishable from the pre-defined feature commands. 
  - Only a subset of the 7-bit ASCII printable characters are allowed: `-/_.:+#*°@%()?`
  - The maximum length is 60 characters.
  - Command name regex: `^[A-Z0-9\/_.:+#*°@%()?-]{1,60}$`
- 🚧 Simple commands cannot be translated yet. In the web-configurator they show up as defined.

#### Command Name Patterns

Even though command names can be freely defined with the allowed characters, the following prefixes should be used.
This allows better integration into Remote Two, like default UI mappings and grouping of similar commands.

- `INPUT_`: source inputs, e.g. `INPUT_AUX1`, `INPUT_TV`, `INPUT_RADIO`
- `APP_`: applications, e.g. `APP_MY_TV_STREAMING`, `APP_INTERNET`
- `MODE_`: mode changing functions, e.g. `MODE_16/9`, `MODE_SURROUND`, `MODE_FOOTBALL`
- `MENU_`: additional menus, e.g. `MENU_SMART_HOME`, `MENU_QUICK`
- `DIGIT_`: additional input digits besides the pre-defined numpad digits, e.g. `DIGIT_10`, `DIGIT_10+`
- `ZONE_`: multi-room functions, e.g. `ZONE_A`, `ZONE_MULTIROOM`

### Press-and-Hold Mode

‼️ New feature in Integration-API 0.22.0

Media-players are mostly TVs, receivers and streaming devices, where a held button has its own meaning: the volume
ramps, the cursor moves on, a long press of the enter key opens a context menu. Without the `press_and_hold` feature,
a held button on the Remote is sent as a series of identical commands. The driver cannot tell a held button from fast
single presses, and it does not know when the button is released.

A media-player entity with the `press_and_hold` feature is told about both. This is the same mode as the
[press mode of the remote-entity](entity_remote.md#press-mode---physical-button-press-and-hold), with the same feature
name, parameter and stop command.

| Button        | Requests to the integration driver                                                             |
|---------------|------------------------------------------------------------------------------------------------|
| Short press   | The command once, without the `press` parameter. Same as without the feature.                  |
| Held          | The command with `press: true`, repeated about every 100-200ms while the button is held.       |
| Released      | `stop_send` with the released command in the `command` parameter.                              |

- The press-and-hold mode is used for commands without parameters and for [simple commands](#simple-commands).
  - It is not used for the `on`, `off` and `toggle` commands, and not for commands with parameters like `volume`,
    `seek` or `select_source`.
- A held button is only sent in the press-and-hold mode. The command is not sent without the `press` parameter first.
- The first request with `press: true` starts the hold. All following requests for the same command only confirm that
  the button is still held, they are not new button presses.
- The `command` parameter of `stop_send` contains the `cmd_id` of the held command, for example `cursor_up`, or the
  name of the simple command.
- The mode is only used for buttons the user presses. Commands of activity sequences and macros are sent as single
  commands.

Implementation notes:
- An integration driver is free to determine what a held button does. This depends on the controlled device:
  - If the device supports key-down and key-up events, send key-down for the first request and key-up when the hold
    ends.
  - If the device has a dedicated long-press function for a command, trigger it instead of the normal command.
  - Otherwise, repeat the command at a rate which suits the device until the hold ends, or execute it only once.
- **MANDATORY stop conditions:** Integration drivers MUST immediately terminate a press-and-hold operation when:
  - the `stop_send` command is received
  - no follow-up request for the command is received within 300ms (configurable timeout)
  - the WebSocket connection from the Remote is closed or interrupted
  - the standby event is received from the Remote
- All requests of the press-and-hold mode should be acknowledged quickly. Waiting for the device can lead to timeouts
  in the user interface.

Compatibility:
- A Remote with an older firmware does not know the feature and ignores it. A held button is then sent as a series
  of commands without the `press` parameter, and no `stop_send` is sent. A driver must therefore still handle
  commands without the `press` parameter.
- A driver without the feature never receives the `press` parameter or the `stop_send` command.

### Media Browsing

Media browsing uses a dedicated WebSocket message and is not part of the standard media-player entity commands.

| msg          | Parameters | Description                                                      |
|:-------------|:-----------|:-----------------------------------------------------------------|
| browse_media | entity_id  | Browse media from a media-player entity.                         |
|              | media_id   | Optional media content ID to restrict browsing.                  |
|              | media_type | Optional media content type to restrict browsing.                |
|              | stable_ids | Optional hint that the client requires stable media identifiers. |
|              | paging     | Optional paging object to limit returned items.                  |

The `media_id` and `media_type` parameters are optional and can be used to restrict browsing to a specific media item
or content type. Both fields can be returned in the browse response on the root item and on every child item to describe
where the item lives in the provider’s hierarchy and how it can be addressed later. For example, for playback or further
browsing.

Integrations must ensure that any `media_id` returned by a given entity is stable and uniquely identifies the item
within that entity. This ensures that it can be reused in subsequent `play_media`, `browse_media` and `search_media`
calls. Integrations may use either one of the pre-defined semantic content types (see [Media Content Types](#media-content-types))
or provider-specific URIs for `media_type`, as long as values are stable and reused consistently.

The maximum length of a `media_id` is 2048 characters, and 255 characters for `media_type`. The same limits apply to the
`browse_media`, `search_media` and `play_media` parameters.

- If the `media_id` of a single item in a browse or search response is too long, the Remote rejects the whole response
  and the client receives an error. Integrations should omit such items.
- Use short identifiers whenever possible. They are sent for every item in a response, and are stored in activities and
  button mappings.
- Remote firmware 2.15.0 and older only supports a `media_id` with up to 255 characters.

Certain media providers may not support stable identifiers, but the integration might be able to use a workaround
generating stable identifiers on the client side. The `stable_ids` parameter is a hint that the client really requires
stable media identifiers in the returned `media_id` and `media_type` fields, because the identifier won't be used right
now to play a media item but sometime in the future.   
Roon is such an example, which generates new media keys for every new browse or search request. Use cases like    
"select an identifier of my favorite playlist, so I can still play it next month" aren't possible with changing
identifiers. As a workaround, the integration driver can return a path structure (`Library/Playlists/Favorite Songs`)
or another sort of identifier that can be used to identify or resolve the item in the future.

**Important:** When using `media_id` and `media_type` values in further calls, they must match the values returned in
the previous `media_browse` response exactly. If an integration returns an empty string (`""`) as value, that exact
empty string will be sent back on later calls and does not mean "no value."

A field is only omitted from a request if it was not present in the response at all or if it was explicitly set to
`null` in the browse response.

The optional `paging` object can be used to retrieve a specific page of media items and to limit result size:

- `limit`: Maximum number of items to return per page: 1 to 100. Default is 10.
- `page`: 1-based page index. Default is 1.

Integrations may return fewer than `limit` items on the last page; clients must not assume the number of items equals
`limit`.

#### Browse Response

The `msg_data` object returned by the `media_browse` command contains the following fields:

| Field       | Type    | Description                                           |
|:------------|:--------|:------------------------------------------------------|
| media       | object  | `BrowseMediaItem` object.                             |
| pagination  | object  | Optional pagination information for this result page. |

`BrowseMediaItem` object:

| Field       | Type    | Description                                                          |
|:------------|:--------|:---------------------------------------------------------------------|
| title       | string  | Display title of the current media item/container.                   |
| subtitle    | string  | Optional subtitle of the current media item/container.               |
| can_browse  | boolean | Item can be used as a parent/container in a new `browse_media` call. |
| can_play    | boolean | Item can be used as a target in `play_media`.                        |
| can_search  | boolean | Item can be used as scope for a `search_media` call.                 |
| media_class | string  | Media class of the current media item.                               |
| media_type  | string  | Provider-specific type or URI of the media item.                     |
| media_id    | string  | Provider-specific identifier of the media item.                      |
| artist      | string  | Optional artist name.                                                |
| album       | string  | Optional album name.                                                 |
| thumbnail   | string  | Optional URL, icon URI or base64 image for artwork.                  |
| duration    | number  | Optional media duration in seconds.                                  |
| items       | array   | Optional `BrowseMediaItem` child items in this container.            |

The `items` array is only present if the current item is a container and contains the same `BrowseMediaItem` objects.
Child items may not contain further child items (only one level of nesting is supported). 

- If a flag is omitted on an item, the default is `false`.
- Integrations should at least provide `can_browse` for items that can be used as `media_id` in follow-up `browse_media`
  calls.
- For leaf items that can be used with `play_media`, integrations should set `can_play: true`.
- Items where all three flags are false should NOT be returned.  
  Otherwise, the item will have no associated command in the user interface.
- The `media_class` and `media_type` fields use the same semantics and values as documented in the [Media Classes](#media-classes)
  and [Media Content Types](#media-content-types) sections.
- The `thumbnail` field can contain artwork for the current item:
  - An icon URI to use a provided icon with the following prefix: `icon://uc:`, for example, `icon://uc:music`.
  - A URL to download the media artwork.
  - A base64 encoded PNG or JPG image.
  - The preferred size is 480x480 pixels, either in JPG or PNG format.
  - Please avoid using encoded images whenever possible. Payloads should be as small as possible.
  - If no thumbnail is provided, a default icon will be used based on `media_class`.

The `pagination` object in the response should contain:

- `count`: Total number of items in the container (not just in the current page). If unknown, this field is not returned.
- `limit`: Number of returned items.
- `page`: The 1-based page index used for this response.

Please refer to the [Integration API specification](https://unfoldedcircle.github.io/core-api/integration/) for the exact
definitions of all data structures.

#### Home Assistant Integration Example with Spotify Media Player

Example request to browse media at the root level:

```json
{
  "kind": "req",
  "id": 50,
  "msg": "browse_media",
  "msg_data": {
    "entity_id": "media_player.spotify"
  }
}
```

Example response:

```json
{
  "kind": "resp",
  "req_id": 50,
  "msg": "media_browse",
  "code": 200,
  "msg_data": {
    "media": {
      "title": "Media Library",
      "can_browse": true,
      "media_class": "directory",
      "media_id": "library",
      "media_type": "spotify://library",
      "items": [
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_playlists",
          "media_type": "spotify://current_user_playlists",
          "title": "Playlists"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_followed_artists",
          "media_type": "spotify://current_user_followed_artists",
          "title": "Artists"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_saved_albums",
          "media_type": "spotify://current_user_saved_albums",
          "title": "Albums"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_saved_tracks",
          "media_type": "spotify://current_user_saved_tracks",
          "title": "Liked songs"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_saved_shows",
          "media_type": "spotify://current_user_saved_shows",
          "title": "Podcasts"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_recently_played",
          "media_type": "spotify://current_user_recently_played",
          "title": "Recently played"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_top_artists",
          "media_type": "spotify://current_user_top_artists",
          "title": "Top Artists"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "current_user_top_tracks",
          "media_type": "spotify://current_user_top_tracks",
          "title": "Top Tracks"
        },
        {
          "can_browse": true,
          "media_class": "directory",
          "media_id": "new_releases",
          "media_type": "spotify://new_releases",
          "title": "New Releases"
        }
      ]
    },
    "pagination": {
      "count": 9,
      "limit": 9,
      "page": 1
    }
  }
}
```

A returned item can be used to continue browsing, if `"can_browse": true` is set.

For example, to continue browsing the returned "Playlists" directory, send a new request with the returned `media_id`
and `media_type` values of that item:

```json
{
  "kind": "req",
  "id": 51,
  "msg": "browse_media",
  "msg_data": {
    "entity_id": "media_player.spotify",
    "media_id": "current_user_playlists",
    "media_type": "spotify://current_user_playlists",
    "paging": {
      "limit": 10,
      "page": 1
    }
  }
}
```

### Media Searching

🚧 This is a development feature and subject to change. There is no UI support yet.

Media searching uses a dedicated WebSocket message and is not part of the standard media-player entity commands.

Note: The filter object is not yet formally defined in the Integration-API. The fields below are examples of possible
filters and are not required.

| msg          | Parameters           | Description                                                      |
|--------------|----------------------|------------------------------------------------------------------|
| search_media | entity_id            | Search for media items in a media-player entity.                 |
|              | query                | Free-text search query.                                          |
|              | media_id             | Optional media content ID to limit the search scope.             |
|              | media_type           | Optional media content type to limit the search scope.           |
|              | stable_ids           | Optional hint that the client requires stable media identifiers. |
|              | filter.media_classes | Optional list of media classes to filter the results.            |
|              | filter.artist        | 🚧 TBD if a set of well-known filters like `artist`              |
|              | filter.album         | 🚧     and `album`, or dynamic                                   |
|              | paging               | Optional paging object to limit returned items.                  |

The `media_id` and `media_type` parameters behave the same as in `browse_media`: they can be used to restrict the
search to a specific container or content type, and integrations should propagate and reuse the values consistently.
Empty strings must be preserved and echoed back as-is. Only omit a field if it was not returned or was explicitly
`null`.

- The optional `filter.media_classes` filter may only contain media classes that are supported by the integration.
  - Supported media classes must be specified in the `search_media_classes` attribute by the integration.
  - Only well-known [Media Classes](#media-classes) should be used without any custom media classes.
- See [Media Browsing](#media-browsing) for a description of the `stable_ids` parameter.
- 🚧 The `filter.artist` and `filter.album` fields are examples of possible future filters and are not yet formally defined.
- The optional `paging` object can be used to retrieve a specific page of media items and to limit result size.

#### Search Response

The `msg_data` object returned by the `media_search` command contains the following fields:

| Field       | Type   | Description                                           |
|:------------|:-------|:------------------------------------------------------|
| media       | array  | `SearchMediaItem` object.                             |
| pagination  | object | Optional pagination information for this result page. |

The `SearchMediaItem` object is identical to the `BrowseMediaItem` object, except it does not contain the `items` field:

| Field       | Type    | Description                                                          |
|:------------|:--------|:---------------------------------------------------------------------|
| title       | string  | Display title of the current media item/container.                   |
| subtitle    | string  | Optional subtitle of the current media item/container.               |
| can_browse  | boolean | Item can be used as a parent/container in a new `browse_media` call. |
| can_play    | boolean | Item can be used as a target in `play_media`.                        |
| can_search  | boolean | Item can be used as scope for a `search_media` call.                 |
| media_class | string  | Media class of the current media item.                               |
| media_type  | string  | Provider-specific type or URI of the media item.                     |
| media_id    | string  | Provider-specific identifier of the media item.                      |
| artist      | string  | Optional artist name.                                                |
| album       | string  | Optional album name.                                                 |
| thumbnail   | string  | Optional URL, icon URI or base64 image for artwork.                  |
| duration    | number  | Optional media duration in seconds.                                  |

#### Example

```json
{
  "kind": "req",
  "id": 124,
  "msg": "search_media",
  "msg_data": {
    "entity_id": "media-1",
    "query": "live",
    "filter": {
      "media_classes": [ "artist", "album"],
      "artist": "Tricky",
      "album": "Pieces"
    },
    "paging": {
      "limit": 5,
      "page": 1
    }
  }
}
```

### Media Playback

Starting a media playback is an optional feature and uses a standard `entity_command` request with the `play_media`
command identifier.

The `media_id` and `media_type` parameters must be the exact same values as returned by `browse_media` or `search_media`.
The integration can support other identifiers for directly playing a specific media item  in activity sequences or
UI commands. 

```json
{
  "kind": "req",
  "id": 125,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "play_media",
    "params": {
      "media_id": "track-456",
      "media_type": "track",
      "action": "PLAY_NOW"
    }
  }
}
```

#### Media Play Action

The `play_media_action` feature allows integrations to define the behavior of the `play_media` command in the optional
`action` parameter. Supported values are defined in the `MediaPlayAction` enum in the Integration-API:
The following actions are pre-defined in the Integration-API and are supported in the UI:

- `PLAY_NOW`: Start playback immediately.
- `PLAY_NEXT`: Add to the queue after the current item.
- `ADD_TO_QUEUE`: Add to the end of the queue.

The `PLAY_NOW` action is the default if no action is specified.

Supported actions must be specified in the `play_media_action` attribute by the integration.

Integrations may support additional actions that are not defined in the `MediaPlayAction` enum, for example, a 
"radio mode." Please note that custom actions might not be exposed in the UI.

### Events

The `entity_change` event must be emitted by the integration driver if the state or an attribute of the media player
changes.

The following attributes are supported:

| Attribute              | Description                                                                                                                                                                                          |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| state                  | New entity [state](#states).                                                                                                                                                                         |
| volume                 | Current volume.                                                                                                                                                                                      |
| muted                  | Mute state.                                                                                                                                                                                          |
| media_position         | Current playback position.                                                                                                                                                                           |
| media_position_updated_at | Time at which `media_position` was valid, see [media position](#media-position).                                                                                                                     |
| media_duration         | Duration of current media.                                                                                                                                                                           |
| media_title            | Current media title.                                                                                                                                                                                 |
| media_artist           | Current media artist.                                                                                                                                                                                |
| media_album            | Current media artist.                                                                                                                                                                                |
| media_image_url        | Current media image url, which will be resized for small and medium representations.<br/>If the player already has multiple sizes it's recommended to use the `_small`, `_med`, `_large` attributes. |
| media_image_url_small  | Current media image url for the small image.                                                                                                                                                         |
| media_image_url_medium | Current media image url for the medium size image.                                                                                                                                                   |
| media_image_url_large  | Current media image url for the large image.                                                                                                                                                         |
| media_type             | Current media content type.                                                                                                                                                                          |
| search_media_classes   | Available search class filters.                                                                                                                                                                      |
| repeat                 | Current repeat mode.                                                                                                                                                                                 |
| shuffle                | Current shuffle mode.                                                                                                                                                                                |
| source                 | Selected source.                                                                                                                                                                                     |
| source_list            | List of available media sources or inputs.                                                                                                                                                           |
| sound_mode             | Selected sound mode.                                                                                                                                                                                 |
| sound_mode_list        | Available sound modes.                                                                                                                                                                               |

At least one attribute must be specified in the `entity_change` message. If the entity `state` and another attribute
changed at the same time, for example if a new track starts playing, they may both be included in the same message.
It's also valid to always send every attribute.

#### Media Content Types

The media content type is for playback/content semantics.
It represents the type of the media content to play or that is **currently playing**.

- Content type of current playing media.
- The play_media command uses `media_type` to tell the integration what semantic category of content is being requested.
- In media search, the search query includes an optional `media_type` used to constrain which content type to search in.

The following media content types are pre-defined:

- `album`
- `app`
- `apps`
- `artist`
- `channel`
- `channels`
- `composer`
- `episode`
- `game`
- `genre`
- `image`
- `movie`
- `music`
- `playlist`
- `podcast`
- `radio`
- `season`
- `track`
- `tv_show`
- `url`
- `video`

The integration may return other values, but the UI will most likely handle them as an "unknown media."

#### Media Classes

The media class is for browser/structure semantics.
It represents how a media item should be presented and **organized in the media browser hierarchy**.

Media classes are used by the frontend and media browser infrastructure to:
- Decide how to render items (folder vs leaf item, icons, metadata fields).
- Decide whether an item is expandable or directly playable.
- Filter results in search or browse operations.

The following media classes are pre-defined:

- `album`
- `app`
- `artist`
- `channel`
- `composer`
- `directory`
- `episode`
- `game`
- `genre`
- `image`
- `movie`
- `music`
- `playlist`
- `podcast`
- `radio`
- `season`
- `track`
- `tv_show`
- `url`
- `video`

The integration may return other values, but the UI will most likely treat them as generic media without custom icons.

#### Media images

- Supported image formats: jpg and png.
- The album art image can either be provided as a single image or as three matching image sizes.
  - Images will automatically be resized to the required sizes.  
    Either from the single image in `media_image_url` or from the individual sizes.
  - Images too large in pixel or file size will be rejected due to resource constraints on the remote.
  - Images can be provided as a URL or as base64 encoded data.
- Preferred image sizes in pixel:
  - Large, for full screen album art: 420 x 420
  - Medium: 100 x 100
  - Small, for thumbnails: 60 x 60

### Command examples

#### on

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "on"
  }
}
```

#### play_pause

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "play_pause"
  }
}
```

#### volume

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "volume",
    "params": {
      "volume": 40
    }
  }
}
```

#### seek

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "seek",
    "params": {
      "media_position": 180
    }
  }
}
```

#### repeat

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "repeat",
    "params": {
      "repeat": "ALL"
    }
  }
}
```

#### shuffle

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "shuffle",
    "params": {
      "shuffle": true
    }
  }
}
```

#### select_sound_mode

Specify a sound mode value contained in the `sound_mode_list` attribute array.

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "select_sound_mode",
    "params": {
      "mode": "MOVIE"
    }
  }
}
```

#### Custom simple command

```json
{
  "kind": "req",
  "id": 123,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "THUMBS_UP"
  }
}
```

#### Press-and-hold command

Requires the `press_and_hold` feature. The request is repeated about every 100-200ms (with an increasing `id`) while
the button is held:

```json
{
  "kind": "req",
  "id": 124,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "cursor_down",
    "params": {
      "press": true
    }
  }
}
```

Once the button is released, the `stop_send` request is sent:

```json
{
  "kind": "req",
  "id": 134,
  "msg": "entity_command",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "cmd_id": "stop_send",
    "params": {
      "command": "cursor_down"
    }
  }
}
```

### Event examples

#### State change event

```json
{
  "kind": "event",
  "msg": "entity_change",
  "cat": "ENTITY",
  "msg_data": {
    "entity_type": "media_player",
    "entity_id": "media-1",
    "attributes": {
      "state": "PLAYING",
      "media_duration": 245,
      "media_position": 1,
      "media_position_updated_at": "2025-03-18T07:30:00.000Z",
      "media_title": "Some title",
      "media_artist": "My artist",
      "media_album": "Best of",
      "media_image_url_large": "http://192.168.1.100/player/current/album_l.png",
      "media_image_url_medium": "http://192.168.1.100/player/current/album_m.png",
      "media_image_url_small": "http://192.168.1.100/player/current/album_s.png"
    }
  }
}
```

## Open issues and missing features

- Define album art image limits
- Playlist handling
