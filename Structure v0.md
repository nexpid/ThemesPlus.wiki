# Intro

Using Vendetta Themes+ is as easy as adding this property to your theme.  
Structure:

- `plus` — object, contains everything
  - version — number, represents what structure version to use

Example:

```json
"plus": {
	"version": 0
}
```

## Custom Icon Colors

Recolors icons. (this changes the color of the icon _completely_!)  
Structure:

- `icons` — object, contains all the icons
  - key — string, codename of an asset (or a [custom icon overlay](./Custom%20Icon%20Overlays.md))
  - value — [color](#the-color-system)

Example:

```json
"plus": {
	"version": 0,
	"icons": {
		"ic_new_pins": [
			"#FAA",
			"#AFA",
			"#AAF",
			"#FAF"
		],
		"emoji": [
			"#AFF"
		]
	}
}
```

Would look like:

| Original                                     | Dark                                     | Light                                     | Amoled                                     | Darker                                     |
| -------------------------------------------- | ---------------------------------------- | ----------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| ![](./assets/icons/ic_new_pins/original.png) | ![](./assets/icons/ic_new_pins/dark.png) | ![](./assets/icons/ic_new_pins/light.png) | ![](./assets/icons/ic_new_pins/amoled.png) | ![](./assets/icons/ic_new_pins/darker.png) |
| ![](./assets/icons/emoji/original.png)       | ![](./assets/icons/emoji/dark.png)       | ![](./assets/icons/emoji/original.png)    | ![](./assets/icons/emoji/dark.png)         | ![](./assets/icons/emoji/dark.png)         |

## Unread Badge Color

Changes the color of the unread badge indicator.
Structure:

- `unreadBadgeColor` — [color](#the-color-system)

Example:

```json
"plus": {
	"version": 0,
	"unreadBadgeColor": "#FFA"
}
```

Would look like:

| Original                                      | Recolored                                      |
| --------------------------------------------- | ---------------------------------------------- |
| ![](./assets/unread-badge-color/original.png) | ![](./assets/unread-badge-color/recolored.png) |

## Custom Icon Overlays

Adds extra customizable layers to icons. You can find the full list[**here**](./CUSTOM_ICON_OVERLAYS.md)

Structure:

- `customOverlays` — boolean, whether custom icon overlays are enabled

Example:

```json
"plus": {
	"version": 0,
	"unreadBadgeColor": "#FAF",
	"icons": {
		"ic_radio_square_checked__overlay": "#FFA"
	},
	"customOverlays": true
}
```

Would look like:

| Original                                                          | Recolored                                                          |
| ----------------------------------------------------------------- | ------------------------------------------------------------------ |
| ![](./assets/custom-overlay/ic_new_pins/original.png)             | ![](./assets/custom-overlay/ic_new_pins/recolored.png)             |
| ![](./assets/custom-overlay/ic_radio_square_checked/original.png) | ![](./assets/custom-overlay/ic_radio_square_checked/recolored.png) |

## Mention Line Color

Recolors the line next to a message where you were mentioned

Structure:

- `mentionLineColor` — [color](#the-color-system)

Example:

```json
"plus": {
	"version": 0,
	"mentionLineColor": "#F00"
}
```

Would look like:

| Original                                      | Recolored                                      |
| --------------------------------------------- | ---------------------------------------------- |
| ![](./assets/mention-line-color/original.png) | ![](./assets/mention-line-color/recolored.png) |

## Icon Pack

Changes how icons look. You can find the full list of iconpacks [**here**](./iconpacks/README.md)

Structure:

- `iconPack` — string, the name of the iconpack

Example:

```json
"plus": {
	"version": 0,
	"iconPack": "rosiecord-plumpy"
}
```

Would look like:

| Original Icons                                                                                                                                             | rosiecord-plumpy                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![](https://raw.githubusercontent.com/Wumpus-Central/Discord-Datamining-Android/main/res/drawable-xxhdpi/images_native_main_tabs_messages.png)             | ![](https://raw.githubusercontent.com/acquitelol/rosiecord/master/Packs/Plumpy/images/native/main_tabs/Messages%403x.png)                           |
| ![](https://raw.githubusercontent.com/Wumpus-Central/Discord-Datamining-Android/main/res/drawable-xxhdpi/images_native_icons_ic_stage_channel_24px.png)    | ![](https://raw.githubusercontent.com/acquitelol/rosiecord/master/Packs/Plumpy/modules/stage_channels/native/images/ic_stage_channel_24px%403x.png) |
| ![](https://raw.githubusercontent.com/Wumpus-Central/Discord-Datamining-Android/main/res/drawable-xxhdpi/images_native_icons_ic_notification_settings.png) | ![](https://raw.githubusercontent.com/acquitelol/rosiecord/master/Packs/Plumpy/images/native/icons/ic_notification_settings%403x.png)               |

# The Color System

A color can be:

- An array of strings, representing a hex code for each theme in this order: **dark, light, amoled, darker** (only the first color is required)
- A string, representing a RawColor that applies to all themes (must begin with `RC_`) ([list of all RawColors](https://github.com/Gabe616/VendettaThemeUtil/blob/main/colors/latest/RawColors.json))
- A string, representing a SemanticColor that applies to the current theme (must begin with `SC_`) ([list of all SemanticColors](https://github.com/Gabe616/VendettaThemeUtil/blob/main/colors/latest/SemanticColors.json))
- A string, a hex code for each theme

Example: (assuming an unthemed client with dark mode)

| Color                      | Preview                         |
| -------------------------- | ------------------------------- |
| `["#FAA", "#AFA", "#AAF"]` | ![](./assets/colors/first.svg)  |
| `RC_SPOTIFY`               | ![](./assets/colors/second.svg) |
| `SC_TEXT_LINK`             | ![](./assets/colors/third.svg)  |
| `#FAF`                     | ![](./assets/colors/fourth.svg) |
