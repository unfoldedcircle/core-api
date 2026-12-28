# Core-API Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

_Changes in the next release_

### Added
- Integration-API 0.22.0: press-and-hold mode for remote and media-player entities, with the new `press_and_hold`
  feature:
  - A remote-entity receives `send_cmd` requests with the `press` parameter while a button is held.
  - A media-player entity receives its commands and simple commands with the `press` parameter while a button is held.
  - Both receive the new `stop_send` command once the button is released.
  - New page [held buttons](doc/entities/held-buttons.md): what a driver receives for a held button with and without the
    feature, and which commands are only sent once.
  - The maximum length of a simple command of a remote-entity is increased from 20 to 60 characters.
- Integration-API: text codes for error responses in `msg_data.code` (`errorCode` schema). A text code refines the
  status code; a client that doesn't know one acts on the status code. Generic codes such as `BAD_REQUEST`,
  `NOT_FOUND` and `SERVICE_UNAVAILABLE`, and finer reasons for status 503: `DEVICE_UNREACHABLE`,
  `DEVICE_UNAUTHORIZED` and `ENTITIES_LOADING`. `get_available_entities` and `get_entity_states` can be answered with
  such a `result` while a driver doesn't know its entities yet.
- User guide with the support center articles about web views and the supported icon and image formats
  (`doc/user-guide`).
- Integration-API driver setup flow:
  - The setup process is no longer bounded by fixed timeouts. The Remote keeps a session alive while a client renews
    it and, while running on battery, caps it with a budget derived from the battery charge level.
  - New `integrationSetupError` values: `DRIVER_UNAVAILABLE`, `INVALID_INPUT`, `ABORTED`, `ALREADY_CONFIGURED` and
    `NOT_SUPPORTED`.
  - New optional `error_message` in the `driver_setup_change` event, to show a driver-provided reason to the user.
  - Rejected user input can be corrected in place (`state: WAIT_USER_ACTION` with `error: INVALID_INPUT`) instead of
    failing the whole setup.
  - New optional `language` in `setup_driver`, so a driver can answer in the user interface language only.
  - Requires a Remote reporting API version `0.55.1` or newer. A driver requiring the new error codes should
    declare this version in `min_core_api`. This is not yet checked at the moment, but a future release of the Remote
    core or the integration libraries will refuse the connection.
- Readiness check for activity and macro sequences.
- Bluetooth HID peripheral support.
- Custom integration installation. 
- Integration-API: add `get_runtime_info` request message to retrieve driver runtime information from the Remote.
- New IR-emitter entity.
- Core APIs: add Wake on WLAN setting to the network configuration.
- WS Core API: new `active_profile_change` event is emitted whenever the active profile has changed.
- REST Core API:
  - Control the [Logdy](https://logdy.dev/) web-app.
  - New custom TV icon resource identifier: `ctv:`
  - Add query parameter to resource type endpoint to filter items.
  - New `sensor` widget for the activity user interface.
- Media-player entity: new attribute `media_position_updated_at`.
  - Integration-API: optional, on the clock of the driver's host. Guidance for integration drivers on when to send a
    new position and timestamp.
  - Core-API: on the Remote's clock, always present with `media_position`. The Remote converts the timestamp of an
    external driver and sets the arrival time for a position without a timestamp.
- Dock 3 external port configuration.
- Voice Assistant support.
- Select Entity support.
- Number Entity support.
- User interface widget documentation with the new slider and number widgets.
- User overrides of entity options in `options.user`: `decimals` of the sensor entity, `decimals` and `display_mode` of
  the number entity.
- Sensor and number entity: value format rules, `null` value while unavailable. Without the `decimals` option, a sensor
  value is shown with at most 2 decimal places, and a number value with the decimal places of `step`, `min` and
  `max`.
- Sensor entity: new device classes `timestamp`, `date` and `duration` for date, time and time span values, which are
  formatted by the UI.
- Media browsing and searching ([feature-and-bug-tracker#70](https://github.com/unfoldedcircle/feature-and-bug-tracker/issues/70)).
- Asynchronous backup export and restore jobs.
- Custom integrations support in backup export and restore operations.
- [Web View Entity](doc/entities/entity_webview.md) support (`webview`) to show a web page on the Remote, provided by
  an integration driver or defined by the user. Supported in Remote firmware 2.14.0 and newer.
  - Core APIs: user-defined web views (at most 1000), global web view settings with the button mapping of the
    fullscreen web view and button presets, and the `webview` activity user interface widget.
  - Web view commands (`open`, `reload`, `clear_cache`, `clear_data`) are executed by the user interface of the Remote,
    also in sequences, macros and button mappings. They are never sent to an integration driver.
  - The Remote now also supports the Integration-API `entity_available` and `entity_removed` events.
  - Device state API for web pages with the `device_api` option: the battery state with `navigator.getBattery()`,
    the `freeze` and `resume` events on `document`, and `window.deviceHost` with the display state, the power source,
    the power profile and standby events. Hidden pages are throttled. The device API simulator for page development is in
    [tools/device-api-simulator](tools/device-api-simulator).
  - Web view test pages for the keys of the Remote and the device state API, with an event log, in
    [tools/webview-test-pages](tools/webview-test-pages), also published with the API documentation.
- Background image for activity and remote user interface pages (`background` with `image`, `scale`, `align` and
  `dim`), in the Core APIs and in the remote entity of the Integration-API.
  - Background images can have the profile page header size 480x275 or the full-screen sizes 480x800 (Remote 3) and
    480x854 (Remote Two) pixels. Up to 100 background images can be stored instead of 50.
- Default background for all pages of an activity or remote user interface (`user_interface.background`), set with
  the new `PATCH /activities/{entityId}/ui` and `PATCH /remotes/{entityId}/ui` operations and the WS messages
  `update_activity_ui` and `update_remote_ui`. A page with its own background shows its own. Also in the remote
  entity of the Integration-API.
- Media player widget: `media_player.show_controls` hides the row of control buttons: shuffle, repeat, media browsing
  and source selection. Supported in Remote firmware 2.15.0 and newer
  ([feature-and-bug-tracker#776](https://github.com/unfoldedcircle/feature-and-bug-tracker/issues/776)).
- Toggle user interface widget (`toggle`) for activity and remote-entity pages: a switch for a two-state entity feature
  (`on_off` of a switch, light, media player, climate or remote entity, `mute` and `shuffle` of a media player), with
  the new toggle-capable features of the entity feature target (`doc/ui-widgets.md`). Also in the remote entity of the
  Integration-API, as power switch of the remote entity itself. Supported in Remote firmware 2.15.0 and newer.
- Color wheel widget (`color_wheel`) for the activity user interface: shows and sets the hue and saturation of a light
  with the `color` feature. Supported in Remote firmware 2.15.0 and newer.
- Web view entity: the HOME button can be changed in the fullscreen web view, e.g. to send the new `BrowserHome` key to
  a page which handles HOME itself. Its default is the new `home` function, which closes the web view and shows the
  home screen. A long press of HOME always closes the web view. In the Core APIs and in the web view entity of the
  Integration-API. Supported in Remote firmware 2.15.0 and newer.

### Changed
- Voice assistant entity: clarified that a voice command ends with either a `finished` or an `error` event, not both.
- Media-player entity: the maximum length of a `media_id` is increased from 255 to 2048 characters for media browsing,
  searching and the `play_media` command. Remote firmware 2.15.0 and older only supports 255 characters.
- Core APIs: resetting all settings (`DELETE /cfg`, `reset_configuration`) requires the `admin` scope.

### Fixed
- Integration-API: the sensor entity option `custom_label` is a plain text, as the Remote implements it, and is
  documented in the sensor entity documentation. The AsyncAPI definition wrongly referenced a language text.
- Integration-API: describe `name` of the driver version (`driverVersion`): the English friendly name of the driver.
- Remote entity: document the value ranges of the `repeat`, `delay` and `hold` parameters of `send_cmd` and
  `send_cmd_sequence`.
- Remote entity: `repeat` of `send_cmd_sequence` repeats the whole sequence (`A B A B`), not each command. The
  documentation said "how many times each command shall be repeated", which reads as `A A B B`.
- Integration-API media browsing and search: `limit` in the `pagination` of a response is the number of returned items,
  as in the AsyncAPI definition and the Remote implementation, not the page size. A request asks for at most 100
  items per page.
- Climate entity: the `hvac_mode` command has the optional `temperature` parameter of the example in the command
  table.
- Core APIs: document how the `limits` of a number parameter and the `items` of a selection parameter in the entity
  command metadata reference the entity the command is configured for.
- Light entity: the `brightness` parameter of the `on` command is 0..255, not a percentage value.
- Integration-API: the sensor entity option `custom_unit` is a plain text, as in the sensor entity documentation and
  the Remote implementation. The AsyncAPI definition wrongly referenced a language text.
- Sensor entity: clarify that the `unit` attribute takes precedence over the option `custom_unit`, and that the option
  is not used for the `binary`, `date`, `duration` and `timestamp` device classes.
- Integration-API: `media_position_updated_at` is a media-player attribute, not a feature. It was wrongly listed in
  the media-player features of the AsyncAPI definition.

---

## 0.10.0-beta - 2024-04-10
### Added
- New media-player entity features: context_menu, settings. Support has been included in firmware v1.7.4.
- New remote-entity for sending commands. This allows to write custom integrations for devices which don't fit a media-player entity.
  - The first integration supporting remote-entity will be Home Assistant.

## 0.9.0-beta - 2024-02-26
### Added
- Media-player entity features ([#32](https://github.com/unfoldedcircle/core-api/issues/32), [feature-and-bug-tracker#56](https://github.com/unfoldedcircle/feature-and-bug-tracker/issues/56), [feature-and-bug-tracker#92](https://github.com/unfoldedcircle/feature-and-bug-tracker/issues/92)):
  - new features: numpad, guide, info, eject, open_close, audio_track, subtitle, record.
  - support "simple commands" for any additional commands not covered by a feature.
- Add hostname and MAC address to version information ([#33](https://github.com/unfoldedcircle/core-api/issues/33)).

### Changed
- Rename media-player `select_sound_mode` command parameter from `sound_mode` to `mode`.
- Integration API: add `reconfigure` flag in `setup_driver` request message to reconfigure a driver.
- Migrated REST- & WebSocket Core-APIs from the core-simulator repository to the `core-api` directory.

## 0.8.0-alpha - 2023-07-15
### Added
- Media-player entity features:
  - new entity states: `STANDBY` and `BUFFERING`
  - new device classes: `set_top_box`, `streaming_box`, `tv`
  - input source selection & sound mode selection
  - new commands for navigation support, channel switching and color button functions

## 0.7.0-alpha - 2023-03-14
### Added
- Initial Dock-API release.
- Driver metadata retrieval with `get_driver_metadata`.
- Integration driver mDNS advertisement documentation.
- Integration driver setup flow API messages and documentation.

### Changed
- Replace `localization.unit_system_metric` & `.temperature_celsius` with `measurement_unit` enum (METRIC, US, UK). 
- Change `localization.languageCode` separator from dash to underscore. New: `en_UK`, `en_US` etc.
- Removed multi-device setup messages in API and replaced it with the driver setup messages.  
  They might be added later or be integrated into the driver setup.

### Fixed
- `inputTypeLabel` definition.
- The API token header field is called `AUTH-TOKEN`.

## 0.6.1-alpha - 2022-06-12
### Added
- Media player entity has a new state `PAUSED`, new attributes `repeat` & `shuffle` and initial `media_type` definitions.
- Link published [API models in Rust](https://github.com/unfoldedcircle/api-model-rs).
- Clarify sensor state, unit and label.

### Changed
- Switching to [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) format for this changelog.

### Fixed
- Integration API: entity discriminator property is `entity_type`
- Fix entity command examples for climate and cover.

## 0.6.0-alpha - 2022-05-01

First public release.

### Added
- Refactor and enhance documentation.
- Prepare AsyncAPI html generation with GitHub action.

### Changed
- Rename `friendly_name` properties to `name`.
- Refactor entity command message: simple object, instead array of objects.
- Clean up, updated message state emojis to reflect current remote-core status.

## 0.5.0-alpha - 2022-03-23
### Added
- Add authentication messages: `auth_required`, `auth`, `authentication`.
- Add `device_id` property in `device_state` event.
- Add WebSockets specific information.

### Changed
- Refactor `driver_version`.
- Refactor documentation structure.

## 0.4.0-alpha - 2022-02-27
### Added
- Add `entity_type` property to messages: `entity_command`, `entity_change`, `entity_state`, `entity_removed`.

### Changed
- Rename `entity_change` property `driver_id` to `device_id`.
- Change `device_state` response message to an event message.
- Change `entity` message:
  - Property `features` is now optional.
  - Cover entity: split `open_close` feature into `open` and `close` features for covers which can only be opened
    programmatically but must be closed manually.
- Change `discovered_device` message property `friendly_name` to multi-language text object.
- Improve entity change message descriptions and reflect changes in AsyncAPI

### Fixed
- Fix request message example in description.

## 0.0.1 - 0.3.0-alpha - 2022-02-18

Internal releases.
