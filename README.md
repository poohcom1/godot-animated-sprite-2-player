⚠️ **Not actively maintained / Looking for maintainers** ⚠️

I'm not currently using this addon in my current project, so it's difficult to maintain. If anyone is interested in taking over, please let me know [here](https://github.com/poohcom1/godot-animated-sprite-2-player/issues/21).

# Godot AnimatedSprite to AnimationPlayer Converter

[<img src="https://img.shields.io/static/v1?label=GODOT&message=Asset%20Library&color=478CBF&labelColor=FFFFFF&style=for-the-badge&logo=godotengine">](https://godotengine.org/asset-library/asset/1605)

A Godot addon to convert animated sprite frames to animations in an animation player. Adds an extra slot in AnimationPlayers' inspector tab to import sprites from an AnimatedSprite.

![](screenshots/usage-example.gif)

## Installation

1. Clone this repository or download from the [Godot Asset Library page](https://godotengine.org/asset-library/asset/1216)
2. Copy `addons/AS2P` to your addons folder (or create a new one if you don't have one)
3. Activate the plugin in your Project Settings and you're ready to go!

## Usage

![](screenshots/inspector-addon.png)

1. Select the `AnimationPlayer` node to import the sprites to.
2. In the drop-down, select the path to the AnimatedSprite to import the sprites from.
3. Click "Import" to convert.

For existing animations, the plugin will automatically update only the necessary tracks

### Additional options

#### Animations selection

![](screenshots/option-animations-selection.png)

This option allows the user to selectively import animations. This is useful to avoid importing old/unused animations from AnimatedSprite,
and to avoid overriding animations that have been manually fine-tuned.

Click on Animations: "M of N Selected" dropdown and uncheck the animations you don't want to import

[usage-example-exclude-animation-godot-4.4.webm](https://github.com/user-attachments/assets/20c585a6-161f-4c96-8a8a-9b60b3966461)

> [!CAUTION]
> The plugin doesn't remember selected animations and will reset selection to Select All next time.
> This makes it easy to accidentally overwrite an animation even if you paid attention the first time, so we don't recommend relying too much on this option.
> In any case, please verify animation changes in your VCS and revert if necessary.
