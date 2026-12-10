# User Interface Widgets

Activity and remote-entity user interfaces consist of pages with a button grid. The user places _user interface items_
in the grid, defines their size and, depending on the item type, links them to an entity command or to an entity.

This page describes the user interface items which are bound to an entity, so called _widgets_, and the shared
_entity feature target_ used by the slider widget, the toggle widget and the Remote 3 touch slider.

The data model is defined in the [REST Core-API](https://unfoldedcircle.github.io/core-api/rest/) in the
`UserInterfaceItem` object. Integration drivers only define entities; the widgets are configured by the user in the
web-configurator, or provided as default user interface by a [remote entity](entities/entity_remote.md#user-interface).

## Item types

| Type         | Bound to                                 | Description                                                                                               |
|--------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| icon         | optional entity command                  | Icon button, either a UC icon or a custom icon.                                                           |
| text         | optional entity command                  | Text button.                                                                                              |
| numpad       | -                                        | Number pad for digit commands.                                                                            |
| media_player | media-player entity                      | Media information and controls of a media-player entity. See [media player widget](#media-player).        |
| sensor       | sensor entity                            | Value and unit of a [sensor entity](entities/entity_sensor.md).                                           |
| select       | select entity                            | Option selection of a [select entity](entities/entity_select.md).                                         |
| slider       | [entity feature](#entity-feature-target) | Slider to read and set a numeric entity feature. See [slider widget](#slider).                            |
| toggle       | [entity feature](#entity-feature-target) | Switch to read and change a two-state entity feature. See [toggle widget](#toggle).                       |
| number       | number entity                            | Value of a [number entity](entities/entity_number.md) as slider or stepper. See [number widget](#number). |
| color_wheel  | light entity                             | Hue and saturation of a [light entity](entities/entity_light.md). See [color wheel widget](#color-wheel). |
| webview      | web view entity                          | Web page of a [web view entity](entities/entity_webview.md). See [web view widget](#web-view).            |

## Entity command parameters

Icon and text items, button mappings and sequence steps send an entity command. If the command has parameters, the
web-configurator shows an editor for them, based on the entity command metadata (`GET /api/cfg/entity/commands` in the
[REST Core-API](https://unfoldedcircle.github.io/core-api/rest/)). The metadata is defined per entity type. The value
range of a number parameter is either a static range, or it's loaded from the entity the command is configured for,
with the same range as the [slider-capable features](#slider-capable-features). For example:

- `set_value` of a number entity: options `min`, `max`, `step` and `unit`.
- `target_temperature` of a climate entity: options `min_temperature`, `max_temperature` and `target_temperature_step`.

## Value formatting

Widgets showing a numeric value, like the sensor, slider and number widgets, format the value with the effective number
of decimal places:

1. The user override in the entity's `options.user.decimals`, see [user overrides](entities/README.md#user-overrides).
2. The `decimals` option of the entity.
3. The automatic format of the entity type, see the value format of the [sensor](entities/entity_sensor.md#value-format)
   and [number](entities/entity_number.md#value-format) entity.

Text values of a sensor entity are shown as they are. The values of the other slider-capable features are shown as
defined in the [slider-capable features](#slider-capable-features).

## Entity feature target

An entity feature target references a feature of an entity which can be read and set: a numeric feature for a slider,
a two-state feature for a toggle. It is used by:

- the [slider widget](#slider) in a user interface page,
- the [toggle widget](#toggle) in a user interface page,
- the [Remote 3 touch slider](#remote-3-touch-slider) configuration of an activity.

```json
{
  "entity_id": "hass.main.light.living_room",
  "feature": "dim"
}
```

| Property  | Required | Description                                                                                                                     |
|-----------|----------|---------------------------------------------------------------------------------------------------------------------------------|
| entity_id | yes      | The entity to control. It must be part of the included entities of the activity. Not used by a toggle widget in the user interface of a remote entity. |
| feature   | no       | One of the [slider-capable features](#slider-capable-features) of the entity, for a toggle widget one of the [toggle-capable features](#toggle-capable-features). Defaults to the default feature of the entity type. |

### Slider-capable features

A slider-capable feature pairs one numeric entity attribute (read) with one entity command (write). The remote knows
the value range, step and formatting of each feature. The following features can be used as entity feature target:

| Entity type  | Feature            | Default | Attribute           | Command                              | Range and step                                                                  | Displayed as                  |
|--------------|--------------------|---------|---------------------|--------------------------------------|---------------------------------------------------------------------------------|-------------------------------|
| number       | value              | ✅       | value               | `set_value { value }`                | Options `min`, `max`, `step`                                                    | value with `decimals`, `unit` |
| light        | dim                | ✅       | brightness          | `on { brightness }`                  | 0..255                                                                          | 0..100 %                      |
| light        | color_temperature  |         | color_temperature   | `on { color_temperature }`           | 0..100, option `color_temperature_steps`                                        | 0..100 %                      |
| media_player | volume             | ✅       | volume              | `volume { volume }`                  | 0..100                                                                          | 0..100                        |
| media_player | seek ¹             |         | media_position      | `seek { media_position }`            | 0..`media_duration` attribute                                                   | mm:ss                         |
| cover        | position           | ✅       | position            | `position { position }`              | 0..100                                                                          | 0..100 %                      |
| cover        | 🚧 tilt_position   |         | tilt_position       | `tilt { tilt_position }`             | 0..100                                                                          | 0..100 %                      |
| climate      | target_temperature | ✅       | target_temperature  | `target_temperature { temperature }` | Options `min_temperature`, `max_temperature`, `target_temperature_step`         | °C / °F                       |

- Default: the feature used if the `feature` property of the entity feature target is not specified.
- `light.color_temperature`: if the light sets the `color_temperature_steps` option, the slider only offers this number
  of positions, spread evenly over 0..100 and rounded to whole numbers. E.g. 3 steps: 0, 50, 100. Without the option,
  the range is 0..100 with a step of 1.
- The feature must be included in the `features` list of the entity, except for the `number.value` feature which is
  always present.
- The feature must have a bounded value range. A number entity with option `min` or `max` set to `null` is unbounded
  and cannot be used as an entity feature target, neither for a slider widget nor for the Remote 3 touch slider. The
  `min` and `max` properties of a slider widget only limit the range of a feature and cannot replace a missing limit.
- ¹ Remote 3 touch slider only. The `seek` feature can't be used for a slider widget: its range changes with every
  track, and the position moves by itself during playback. Seeking in a user interface page belongs in the
  media-player widget.
- 🚧 Planned feature.

### Toggle-capable features

A toggle-capable feature pairs one two-state entity attribute (read) with an on and an off command (write), and
optionally a toggle command. The following features can be used as entity feature target of a toggle widget:

| Entity type  | Feature | Default | On when                                           | On command                    | Off command                    | Toggle command | Required entity features              |
|--------------|---------|---------|---------------------------------------------------|-------------------------------|--------------------------------|----------------|---------------------------------------|
| switch       | on_off  | ✅       | `state` = ON                                      | `on`                          | `off`                          | `toggle`       | -                                     |
| light        | on_off  | ✅       | `state` = ON                                      | `on`                          | `off`                          | `toggle`       | -                                     |
| media_player | on_off  | ✅       | `state` = ON, PLAYING, PAUSED, BUFFERING, STANDBY | `on`                          | `off`                          | `toggle`       | `on_off`                              |
| media_player | mute    |         | `muted` = true                                    | `mute`                        | `unmute`                       | `mute_toggle`  | `mute_toggle`, or `mute` and `unmute` |
| media_player | shuffle |         | `shuffle` = true                                  | `shuffle { "shuffle": true }` | `shuffle { "shuffle": false }` | -              | `shuffle`                             |
| climate      | on_off  | ✅       | `state` other than OFF                            | `on`                          | `off`                          | -              | `on_off`                              |
| remote       | on_off  | ✅       | `state` = ON                                      | `on`                          | `off`                          | `toggle`       | `on_off`                              |

- Default: the feature used if the `feature` property of the entity feature target is not specified.
- Every other state or value is off: e.g. `OFF`, `UNKNOWN`, or an attribute which was never reported.
- Required entity features: the `features` list of the entity must contain them. The `on_off` feature of a switch and
  a light is always present.
- The toggle command is only sent to an entity with the feature of that command: `toggle` or `mute_toggle`.
- A media player or remote entity with the `toggle` feature only has no known on / off state and can't be used for the
  `on_off` feature.
- `shuffle` has no toggle command: the `shuffle` command is sent with the opposite of the current value.
- A cover is not toggle-capable: it has moving states, a stop command and a position. Use icon or text items with the
  `open`, `close` and `stop` commands, or a [slider widget](#slider) with the `position` feature.

## Media player

> [!NOTE]
> The `media_player` settings object is supported in Remote firmware 2.15.0 and newer. Older firmware ignores it and
> always shows the controls.

The media player widget shows the artwork, the media information and the controls of a
[media-player entity](entities/entity_media_player.md). The entity is set in the `media_player_id` property of the
user interface item and must be an included entity of the activity.

### Configuration

The optional settings are set in the `media_player` property of the user interface item:

```json
{
  "type": "media_player",
  "media_player_id": "appletv.main",
  "media_player": {
    "show_controls": false
  },
  "location": { "x": 0, "y": 0 },
  "size": { "width": 4, "height": 4 }
}
```

| Property      | Type    | Default | Description                                                                                         |
|---------------|---------|---------|-----------------------------------------------------------------------------------------------------|
| show_controls | boolean | true    | Show the row of control buttons: shuffle, repeat, media browsing and source selection. See [controls](#controls). |

Without the `media_player` property, all settings have their default.

### Controls

- If the widget is large enough, a row of control buttons is shown below the media information: shuffle, repeat,
  media browsing and source selection.
- A button is only shown if the media-player entity supports its feature: `shuffle`, `repeat`, `browse_media` or
  `search_media`, and `select_source` with a non-empty `source_list` attribute.
- With `show_controls: false`, the row is hidden, e.g. for a video player where shuffle and repeat aren't used.
- The space of a hidden row, or of a row without a supported button, is used for the artwork.
- The activity bar on the pages, which shows the media information of the first media player widget of a running
  activity, follows the `show_controls` setting of that widget.

## Slider

The slider widget renders a horizontal or vertical slider for an [entity feature target](#entity-feature-target). The
current value is read from the entity attribute and updated with every `entity_change` event. Moving the slider sends
the entity command with the new value.

### Configuration

The slider configuration is set in the `slider` property of the user interface item:

```json
{
  "type": "slider",
  "text": "Volume",
  "slider": {
    "entity_id": "denon.avr.zone_2",
    "feature": "volume",
    "style": "bar",
    "show_value": true,
    "icon_min": "uc:volume-low",
    "icon_max": "uc:volume-high",
    "max": 60,
    "update_mode": "live"
  },
  "location": { "x": 0, "y": 5 },
  "size": { "width": 4, "height": 1 }
}
```

| Property    | Type    | Default      | Description                                                                                                                                                              |
|-------------|---------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| entity_id   | string  | required     | Entity to control. See [entity feature target](#entity-feature-target).                                                                                                  |
| feature     | string  | type default | Slider-capable feature of the entity. See [entity feature target](#entity-feature-target).                                                                               |
| show_name   | boolean | false        | Show the entity name as widget label instead of the item's `text` field.                                                                                                 |
| show_value  | boolean | true         | Show the current value and unit. See [value formatting](#value-formatting).                                                                                              |
| icon_min    | string  |              | Optional icon identifier shown at the minimum end of the slider.                                                                                                         |
| icon_max    | string  |              | Optional icon identifier shown at the maximum end of the slider.                                                                                                         |
| min         | number  | feature min  | Optional lower limit of the slider. Clamped to the value range of the feature.                                                                                           |
| max         | number  | feature max  | Optional upper limit of the slider. Clamped to the value range of the feature.                                                                                           |
| update_mode | enum    | on_release   | `on_release`: the value is sent once when the slider is released. `live`: values are sent while moving the slider, at most every 200 ms, and the final value on release. |
| style       | enum    | default      | Visual style: `default`, `bar` or `buttons`. See [styles](#styles).                                                                                                      |
| color       | enum    | auto         | Fill color: `auto`, `neutral`, `entity` or `gradient`. See [color](#color).                                                                                              |
| fill        | enum    | auto         | How the value is drawn: `auto`, `start`, `center` or `cursor`. See [fill](#fill).                                                                                        |

Label rules are the same as for the sensor and select widgets: if the item's `text` field is set, it is used as widget
label, except if `show_name` is `true`. If no label should be shown, omit `text` and leave `show_name` at `false`.

### Orientation and size

The orientation is derived from the item size: if the height is larger than the width, the slider is vertical,
otherwise horizontal. Minimum sizes are 2x1 for a horizontal slider and 1x2 for a vertical slider.

| Size  | Orientation |
|-------|-------------|
| 4 x 1 | horizontal  |
| 2 x 1 | horizontal  |
| 1 x 3 | vertical    |
| 2 x 2 | horizontal  |

### Styles

| Style   | Description                                                                                                                                                                       |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| default | Thin slider: a rounded track with a fill up to the value. The label and value are shown above the track. This is the style of existing sliders.                                  |
| bar     | Level bar: the whole widget is the track, with the same look as the brightness bar of the light detail view. Label, value and icons are drawn inside the bar.                   |
| buttons | Stepper: the value between a decrease and an increase button. Each press sends the feature command with the current value minus or plus one step, for a `number` entity the `decrement` and `increment` commands. |

- The [orientation and size](#orientation-and-size) rules apply to all styles. A vertical stepper has the increase
  button at the top.
- `bar`: dragging changes the value relative to the current value, by the distance moved. A tap without movement doesn't
  change the value. A touch that starts on the slider belongs to the slider and doesn't swipe the page.
- `buttons`: the `update_mode`, `icon_min`, `icon_max`, `color` and `fill` properties have no effect.
- `buttons`: one step is one step of the shown value. For `light.dim`, which is shown as 0..100 %, that is 1 %
  (2.55 of 0..255, rounded). For the other features it's the step of the feature, e.g. the `step` option of a
  number entity or the `target_temperature_step` of a climate entity.
- The Remote 3 touch slider has no style. These properties only exist for the slider widget.

### Color

The colors are roles of the Remote UI theme, not fixed color values. A theme or a design update can change the actual
colors without a configuration change.

| Color    | Fill                                                                                                                                  |
|----------|---------------------------------------------------------------------------------------------------------------------------------------|
| auto     | The default of the feature, see [style defaults](#style-defaults).                                                                    |
| neutral  | The primary foreground color of the theme. The track uses the surface color of the theme.                                             |
| entity   | The current color of the light, from the `hue` and `saturation` attributes. Only for the `light.dim` feature of a light with the `color` feature, other features use `auto`. A light without the `color` feature, or without a known color, uses `neutral`. |
| gradient | The data gradient of the feature, see [style defaults](#style-defaults). Features without a gradient use `neutral`.                   |

### Fill

| Fill   | Description                                                                                                  |
|--------|--------------------------------------------------------------------------------------------------------------|
| auto   | The default of the feature, see [style defaults](#style-defaults).                                           |
| start  | Fill from the minimum end to the value.                                                                      |
| center | Fill from 0 to the value, e.g. for a bass level of -10..+10 dB. Only if the range includes 0, otherwise `start` is used. |
| cursor | No fill, only a marker at the value, e.g. for a color temperature.                                          |

If the feature has 10 positions or fewer, e.g. `light.color_temperature` with `color_temperature_steps` 3, the slider
shows the positions and snaps to the nearest one on release.

### Style defaults

| Feature                    | `auto` color | Gradient                                     | `auto` fill                                  |
|----------------------------|--------------|----------------------------------------------|----------------------------------------------|
| number.value               | neutral      | -                                            | `center` if `min` < 0 < `max`, else `start`  |
| light.dim                  | neutral      | dark to primary foreground                   | start                                        |
| light.color_temperature    | gradient     | cool (0 %, coldest) to warm (100 %, warmest) | cursor                                       |
| media_player.volume        | neutral      | -                                            | start                                        |
| cover.position             | neutral      | -                                            | start                                        |
| cover.tilt_position        | neutral      | -                                            | start                                        |
| climate.target_temperature | neutral      | cool to heat                                 | start                                        |

### Limiting the range

The optional `min` and `max` properties limit the slider to a sub-range of the feature. This allows for example a
"safe volume" slider which never exceeds 60, or a brightness slider which cannot switch the light off. The limits are
clamped to the value range of the feature. If the current entity value is outside the slider range, the slider shows
it at the nearest end.

### Value updates and feedback

- While the user moves the slider, the widget shows the selected value immediately.
- After the command has been sent, the widget follows the entity attribute from the `entity_change` events.
- If the integration driver doesn't confirm the new value within a few seconds, the widget falls back to the last known
  attribute value. Exception: [number entities](entities/entity_number.md) with option `readable: false` keep the last
  sent value.
- `update_mode: live` is recommended for lights and volume, `on_release` for setpoints and covers. The remote never
  sends more than one command per 200 ms in live mode.

### Physical buttons

If the screen offers D-pad navigation of the user interface items and a slider widget has the focus, the left and
right buttons (up and down for a vertical slider) decrease and increase the value by one step:

- `number` entity: `decrement` / `increment` commands.
- Other entity types: the feature command with the current value plus or minus the step size.

## Toggle

> [!NOTE]
> The toggle widget is supported in Remote firmware 2.15.0 and newer.

The toggle widget renders a switch for an [entity feature target](#entity-feature-target) with a
[toggle-capable feature](#toggle-capable-features), e.g. to switch a light, to mute an amplifier, to turn shuffle on or
to turn a climate device on and off. The current state is read from the entity attribute and updated with every
`entity_change` event. A tap sends the entity command to change the state.

### Configuration

The toggle configuration is set in the `toggle` property of the user interface item:

```json
{
  "type": "toggle",
  "text": "Mute",
  "icon": "uc:volume-xmark",
  "toggle": {
    "entity_id": "denon.avr.zone_2",
    "feature": "mute",
    "label_position": "left"
  },
  "location": { "x": 0, "y": 5 },
  "size": { "width": 2, "height": 1 }
}
```

| Property       | Type    | Default      | Description                                                                                |
|----------------|---------|--------------|--------------------------------------------------------------------------------------------|
| entity_id      | string  | required ¹   | Entity to control. See [entity feature target](#entity-feature-target).                    |
| feature        | string  | type default | Toggle-capable feature of the entity. See [entity feature target](#entity-feature-target). |
| show_name      | boolean | false        | Show the entity name as widget label instead of the item's `text` field.                   |
| label_position | enum    | left         | `left`: the label is shown left of the switch. `top`: the label is shown above the switch. |

¹ Not used in the user interface of a remote entity, see [toggle in a remote entity](#toggle-in-a-remote-entity).

The widget has one look, the switch of the settings screens of the Remote. There is no style option. The switch shows
the state of its label: a "Mute" switch is on while the player is muted.

Label rules are the same as for the sensor, select and slider widgets: if the item's `text` field is set, it is used as
widget label, except if `show_name` is `true`. If no label should be shown, omit `text` and leave `show_name` at
`false`: only the switch is shown.

The optional `icon` field of the item is shown left of the label, or alone if there is no label. The icon doesn't
change with the state.

### Layout and size

The switch has a fixed size and doesn't grow with the item. The minimum and default item size is 1x1.

| Size  | Layout                                                             |
|-------|--------------------------------------------------------------------|
| 1 x 1 | The switch, with an optional short label or icon above it.         |
| 2 x 1 | Label and switch in one row, or the label above the switch.        |
| 4 x 1 | Full row: icon, label and switch, like a row of a settings screen. |

- `left`: icon and label are left aligned, the switch is right aligned.
- `top`: icon and label are centered above the centered switch.
- An item with a width of 1 always uses `top`.
- The label is shown on one line and truncated if it doesn't fit.

### Commands

A tap on the widget sends one entity command:

1. The toggle command of the feature, if the entity has the feature of that command (`toggle`, `mute_toggle`).
2. Otherwise the off command if the widget shows on, and the on command if it shows off.

With an unknown state the widget shows off. The remote doesn't ask for a confirmation.

### State updates and feedback

- The switch changes immediately when the user taps it.
- After the command has been sent, the widget follows the entity attribute from the `entity_change` events.
- If the command fails, the switch returns immediately. If the integration driver doesn't confirm the new state within
  a few seconds, the widget falls back to the last known state. Exception: [switch entities](entities/entity_switch.md)
  with option `readable: false` keep the shown state.
- While a command of the widget is not answered, further taps are ignored.
- An unavailable entity is shown as inactive and doesn't accept a tap.
- If the entity no longer has the required features, the widget is shown as not supported and sends nothing.

### Toggle in a remote entity

A toggle widget can also be placed in the user interface of a [remote entity](entities/entity_remote.md#user-interface),
by the user or in the default user interface of an integration driver. The target is always the remote entity itself
with the `on_off` feature: a power switch showing the state of the controlled device.

- `entity_id` is not used and removed by the Remote, like the `entity_id` of a command in a remote-entity page.
- `feature` is `on_off` or omitted. The `toggle` object can be empty or omitted.
- The remote entity must have the `on_off` feature. A remote entity with the `toggle` feature only is refused.
- An invalid toggle item in the default user interface of an integration driver is removed by the Remote with a
  warning in its log, the rest of the entity is kept: a `toggle` object which can't be read, a `feature` other than
  `on_off`, or a remote entity without the `on_off` feature.

```json
{
  "type": "toggle",
  "text": "Power",
  "icon": "uc:power-on",
  "toggle": {},
  "location": { "x": 0, "y": 0 },
  "size": { "width": 2, "height": 1 }
}
```

### Rules

The Remote checks the following rules when a user interface page is created or updated:

- Activity: the `toggle` configuration with `entity_id` is required, and the entity must be an available, included
  entity of the activity.
- The entity type must have a [toggle-capable feature](#toggle-capable-features), and `feature`, if set, must be one
  of them.
- The entity must have the required entity features of the feature.
- Remote entity: see [toggle in a remote entity](#toggle-in-a-remote-entity).

A rule violation is refused with error code `400` and `code: VALIDATION_ERROR`. The `errors` array contains the invalid
field and a field error code:

| Field                           | Code      | Description                                                                                                   |
|---------------------------------|-----------|---------------------------------------------------------------------------------------------------------------|
| `items[{pos}].toggle`           | REQUIRED  | Activity: the `toggle` configuration is missing.                                                              |
| `items[{pos}].toggle`           | INVALID   | Remote entity: the remote entity doesn't have the `on_off` feature.                                           |
| `items[{pos}].toggle.entity_id` | REQUIRED  | Activity: the `entity_id` is missing.                                                                         |
| `items[{pos}].toggle.entity_id` | NOT_FOUND | Activity: the entity is not an included entity of the activity, or not available.                            |
| `items[{pos}].toggle.entity_id` | INVALID   | Activity: the entity type has no toggle-capable feature, or, without `feature`, the entity lacks the required entity features of the default feature. |
| `items[{pos}].toggle.feature`   | INVALID   | Not a toggle-capable feature of the entity type, or the entity lacks its required entity features. Remote entity: not `on_off`. |

`{pos}` is the 0-based position of the item in the `items` array of the page.

An integration driver can change the features of an entity later: a stored widget whose feature is missing is shown as
not supported. A widget is removed automatically when its entity is removed from the included entities of the
activity.

### Physical buttons

The OK button acts like a tap only if the screen offers D-pad navigation of the user interface items and a toggle
widget has the focus. The activity pages of the Remote don't offer this: map the toggle command of the entity, or its
on and off commands, to a button of the activity instead.

## Number

The number widget shows a [number entity](entities/entity_number.md) either as a slider, or as a value field with
decrement and increment buttons (stepper).

### Configuration

The number widget configuration is set in the `number` property of the user interface item:

```json
{
  "type": "number",
  "text": "Bass",
  "number": {
    "number_id": "amp-1_bass",
    "display_mode": "auto"
  },
  "location": { "x": 0, "y": 4 },
  "size": { "width": 4, "height": 1 }
}
```

| Property     | Type    | Default  | Description                                                                                         |
|--------------|---------|----------|-----------------------------------------------------------------------------------------------------|
| number_id    | string  | required | Number entity to show. Must be a configured number entity.                                          |
| show_name    | boolean | false    | Show the entity name as widget label instead of the item's `text` field.                            |
| display_mode | enum    | auto     | Representation: `auto`, `slider` or `stepper`. See [representation](#representation).               |
| step         | number  |          | Step size of the decrement and increment buttons. If not set, the entity's `step` option is used. See [commands](#commands). |

Label rules are the same as for the sensor, select and slider widgets.

Like the sensor and select widgets, the number entity doesn't have to be an included entity of the activity. This is
different from the [slider widget](#slider), whose [entity feature target](#entity-feature-target) must be included.

### Representation

- The widget's `display_mode` defines the representation:

  | display_mode | Representation                                                                                   |
  |--------------|--------------------------------------------------------------------------------------------------|
  | auto         | The effective [display mode](entities/entity_number.md#display-mode) of the entity: the user override, otherwise the `display_mode` option of the entity, otherwise `auto`. |
  | slider       | A slider.                                                                                        |
  | stepper      | A value field with decrement and increment buttons.                                              |

  The widget's `slider` or `stepper` takes precedence over the display mode of the entity, including the user
  override.
- An unbounded number entity, with `min` or `max` set to `null`, is always shown as a stepper, also with
  `display_mode: slider`.
- The slider representation is the [slider widget](#slider) with the defaults: `style: default`, `color: auto` and
  `fill: auto`, so the fill starts at 0 if the range spans 0.
- The value is shown with the unit and the effective number of decimal places. See
  [value formatting](#value-formatting).
- Decimal places are an entity setting, not a widget setting, so a value is shown the same everywhere.
- For a slider with additional settings, like limits, icons, styles or live updates, use the [slider widget](#slider).
- The orientation and the minimum size of the slider representation are the same as for the
  [slider widget](#orientation-and-size).

### Commands

- Stepper: the decrement and increment buttons send the `decrement` and `increment` commands. With the widget's `step`
  set, it is sent as `step` parameter. Without it, the commands are sent without `step`, and the integration driver
  uses the `step` option of the entity.
- The widget's `step` should be a multiple of the entity's `step` option. The UI doesn't round it.
- Slider: the `set_value` command is sent when the slider is released.
- The UI may allow entering a value directly, e.g. by tapping the value. The value is sent with the `set_value`
  command.
- If the screen offers D-pad navigation of the user interface items and the widget has the focus, the left and right
  buttons (up and down for a vertical slider) send the `decrement` and `increment` commands, with the widget's `step`
  as for the stepper.

The value updates and feedback are the same as for the [slider widget](#value-updates-and-feedback).

## Color wheel

> [!NOTE]
> The color wheel widget is supported in Remote firmware 2.15.0 and newer.

The color wheel widget shows and sets the color of a [light entity](entities/entity_light.md) with the `color` feature
in an activity user interface page, like the color wheel of the light's detail screen.

### Configuration

The color wheel widget configuration is set in the `color_wheel` property of the user interface item:

```json
{
  "type": "color_wheel",
  "text": "Ceiling",
  "color_wheel": {
    "entity_id": "hass.main.light.living_room",
    "show_name": false,
    "label_position": "top",
    "update_mode": "on_release"
  },
  "location": { "x": 0, "y": 0 },
  "size": { "width": 3, "height": 3 }
}
```

| Property       | Type    | Default    | Description                                                                                                                                                    |
|----------------|---------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| entity_id      | string  | required   | Light entity to control. Must be an included entity of the activity and have the `color` feature.                                                              |
| show_name      | boolean | false      | Show the entity name as widget label instead of the item's `text` field.                                                                                       |
| label_position | enum    | top        | `top`: the label is shown above the wheel. `bottom`: the label is shown below the wheel.                                                                       |
| update_mode    | enum    | on_release | `on_release`: the color is sent once when the wheel is released. `live`: colors are sent while dragging, at most every 200 ms, and the final color on release. |

Label rules are the same as for the sensor, select and slider widgets: if the item's `text` field is set, it is used as
widget label, except if `show_name` is `true`. If no label should be shown, omit `text` and leave `show_name` at
`false`. The item's `icon` field is not used.

A light has one color, so the widget has no `feature` property. The brightness and the color temperature of a light are
set with the [slider widget](#slider) features `light.dim` and `light.color_temperature`, the on / off state with the
[toggle widget](#toggle).

### Size

The widget needs at least 2 x 2 grid fields, the default size of an item is 1 x 1. In a larger item, also one that
isn't square, the wheel takes the largest circle that fits next to the label and is centered.

### Color

- The wheel shows the hue as the angle and the saturation as the distance from the center: white in the center, full
  saturation at the rim. The wheel is drawn at full brightness, independent of the brightness of the light.
- The current color is read from the `hue` (0..360) and `saturation` (0..255) attributes and updated with every
  `entity_change` event. Without both attributes, no color is marked on the wheel.
- Picking a color sends the `on` command with the `hue` and `saturation` parameters. The brightness of the light isn't
  changed. A light that is off is switched on.
- `update_mode: on_release` is the behavior of the light's detail screen. The remote never sends more than one command
  per 200 ms in live mode.
- The value updates and feedback are the same as for the [slider widget](#value-updates-and-feedback).
- The widget has no physical button control. Map a light command to a button to control the light by key.

### Rules

The Remote checks the following rules when a user interface page is created or updated:

- The `color_wheel` configuration with `entity_id` is required.
- The light must be an included entity of the activity, like the target of a slider widget.
- The light must have the `color` feature.
- Minimum size: 2 × 2 grid fields. The item `size` is required, since the default size of an item is 1 × 1.
- The widget is not available in the user interface of a remote entity. A color wheel item in the user interface that
  an integration driver provides for a remote entity is removed.

A rule violation is refused with error code `400` and `code: VALIDATION_ERROR`. The `errors` array contains the invalid
field and a field error code:

| Field                                | Code          | Description                                                                         |
|--------------------------------------|---------------|-------------------------------------------------------------------------------------|
| `items[{pos}].color_wheel`           | REQUIRED      | The `color_wheel` configuration is missing.                                         |
| `items[{pos}].color_wheel.entity_id` | NOT_FOUND     | The entity is not an available included entity of the activity.                     |
| `items[{pos}].color_wheel.entity_id` | INVALID       | The entity is not a light, or the light has no `color` feature.                     |
| `items[{pos}].size`                  | RANGE         | The item is smaller than the minimum size. Parameters `min_width` and `min_height`. |
| `items[{pos}].type`                  | NOT_SUPPORTED | Color wheel widgets are not supported in the user interface of a remote entity.     |

`{pos}` is the 0-based position of the item in the `items` array of the page.

If the light loses the `color` feature or becomes unavailable after the page was saved, the widget is shown as not
supported or unavailable and sends nothing. The widget is removed automatically when the light is removed from the
included entities of the activity.

## Web view

> [!NOTE]
> The web view widget is supported in Remote firmware 2.14.0 and newer.

The web view widget shows the web page of a [web view entity](entities/entity_webview.md) in an activity user interface
page, e.g. a dashboard next to the media player controls.

### Configuration

The web view widget configuration is set in the `webview` property of the user interface item:

```json
{
  "type": "webview",
  "webview": {
    "webview_id": "uc_web.main.0f3b6f0e-6b8c-4a43-9d38-2b1e8a3f0c11",
    "interactive": true,
    "zoom": 60
  },
  "location": { "x": 0, "y": 0 },
  "size": { "width": 4, "height": 4 }
}
```

| Property    | Type    | Default     | Description                                                                                                                       |
|-------------|---------|-------------|-----------------------------------------------------------------------------------------------------------------------------------|
| webview_id  | string  | required    | Web view entity to show. Must be an included entity of the activity.                                                             |
| interactive | boolean | true        | `true`: touch input is sent to the page. `false`: the page is only shown, and a tap opens the [fullscreen web view](entities/entity_webview.md#fullscreen-web-view). |
| zoom        | integer | entity zoom | Page zoom of the widget in percent: 25..400. If not set, the effective `zoom` option of the entity is used: the user override, otherwise the option of the entity. |

The widget has no label: the item's `text` field is not used.

### Rules

The Remote checks the following rules when a user interface page is created or updated:

- The `webview` configuration with `webview_id` is required.
- The web view entity must be an included entity of the activity, like the media-player entity of a media widget.
- An activity can contain at most one web view widget, over all its pages.
- Minimum size: 3 × 3 grid fields. The item `size` is required, since the default size of an item is 1 × 1.
- The widget is not available in the user interface of a remote entity.

A rule violation is refused with error code `400` and `code: VALIDATION_ERROR`. The `errors` array contains the invalid
field and a field error code:

| Field                             | Code          | Description                                                                         |
|-----------------------------------|---------------|-------------------------------------------------------------------------------------|
| `items[{pos}].webview`            | REQUIRED      | The `webview` configuration is missing.                                             |
| `items[{pos}].webview.webview_id` | NOT_FOUND     | There is no configured entity with this identifier.                                 |
| `items[{pos}].webview.webview_id` | INVALID       | The entity is not a web view entity.                                                |
| `items[{pos}].webview.webview_id` | NOT_INCLUDED  | The web view entity is not an included entity of the activity.                     |
| `items[{pos}].webview.zoom`       | RANGE         | The zoom is outside of 25..400. Parameters `min` and `max`.                         |
| `items[{pos}].size`               | RANGE         | The item is smaller than the minimum size. Parameters `min_width` and `min_height`. |
| `items[{pos}].type`               | LIMIT         | The activity already has a web view widget, on this or another page. Parameter `max`. |
| `items[{pos}].type`               | NOT_SUPPORTED | Web view widgets are not supported in the user interface of a remote entity.        |

`{pos}` is the 0-based position of the item in the `items` array of the page.

Example:

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid web view widget",
  "errors": [
    {
      "field": "items[2].size",
      "field_errors": [
        {
          "code": "RANGE",
          "message": "A web view widget needs at least 3 x 3 grid fields",
          "params": { "min_width": 3, "min_height": 3 }
        }
      ]
    }
  ]
}
```

### Behaviour

- The page is loaded when the activity user interface page with the widget is shown, and unloaded when the page is
  left. A loaded page needs a lot of memory, which is the reason for the limit of one web view widget per activity.
- The UI shows one web page at a time: while a fullscreen web view is open, the page of the widget is unloaded and
  loaded again afterwards.
- An interactive widget receives the touch input: swiping on the widget scrolls the page and doesn't switch the user
  interface page. Make sure that a part of the page grid stays free for swiping, or use a non-interactive widget.
- The physical buttons keep the button mapping of the activity, e.g. the volume buttons. The
  [commands](entities/entity_webview.md#commands) of the web view entity, e.g. `webview.reload`, can be mapped to a
  button or placed as an icon or text item on a page.
- The widget shows no dialogs of the page and no login dialog, see the
  [activity widget](entities/entity_webview.md#activity-widget) of the web view entity.
- If the web view entity is deleted or unavailable, or the Remote has no web view support, the widget shows a
  placeholder with an icon. The widget is only removed automatically when the web view entity is removed from the
  included entities of the activity.

### Opening the web view fullscreen

An icon or text item with the command `webview.open` opens the web view fullscreen, on top of the activity screen.
Closing it returns to the activity. The web view entity must be an included entity of the activity. A page doesn't
need a web view widget for this. In the fullscreen web view, the physical buttons have the actions of the web view
[buttons](entities/entity_webview.md#buttons), e.g. VOLUME up and down zoom the page by default, or keep the button
mapping of the activity with the action `pass`.

```json
{
  "type": "text",
  "text": "Dashboard",
  "command": {
    "entity_id": "uc_web.main.0f3b6f0e-6b8c-4a43-9d38-2b1e8a3f0c11",
    "cmd_id": "webview.open"
  },
  "location": { "x": 0, "y": 5 },
  "size": { "width": 2, "height": 1 }
}
```

## Remote 3 touch slider

The Remote 3 touch slider is configured per activity in the `touch_slider` option with an
[entity feature target](#entity-feature-target). If no target is specified, the default touch slider feature is
active. The same [slider-capable features](#slider-capable-features) are supported as targets, including the
touch slider only feature `media_player.seek`.

```json
{
  "touch_slider": {
    "enabled": true,
    "target": {
      "entity_id": "amp-1_bass",
      "feature": "value"
    }
  }
}
```
