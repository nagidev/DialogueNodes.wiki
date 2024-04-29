# Dialogue Nodes - Documentation

## Introduction
Dialogue Nodes is an plugin made for the Godot game engine to assist in the creation of branching dialogues and display the dialogues in your games. The plugin adds a new editor tab which you would use for creating, editing and testing your dialogues. Additionally, the plugin also introduces a new Node: DialogueBox, which you can add to your scene to display dialogues in your game. The focus of this plugin is to keep the process of adding dialogues to your game as intuitive, simple and straightforward as can be.

## Installation And Setup
### Install From the AssetLib (Recommended method)
The easiest way to install Dialogue Nodes is using the AssetLib within the Godot engine.
- With your game project open in Godot, open the AssetLib and search for "Dialogue Nodes".

![Search for Dialogue Nodes](https://github.com/nagidev/DialogueNodes/assets/38583283/0db8287c-34ea-4d20-926d-51dccc3af74e)

- Select **Dialogue Nodes** by Nagi, and click the download button.

![Click download](https://github.com/nagidev/DialogueNodes/assets/38583283/b2d8b2ee-15a8-41c4-ad84-7b1e88547330)

- In the next step, open the asset content list and deselect the examples folder in case you don't wish to include the example dialogue files (First time users are recommended to keep the examples folder for exploring the example dialogues).

![Select the dialogue_nodes folder](https://github.com/nagidev/DialogueNodes/assets/38583283/a5308dcc-361d-4f9e-90ad-cfb3322c4d1d)

- Click install and you should see a popup stating "Dialogue Nodes was installed successfully". Click OK.

![Installation success](https://github.com/nagidev/DialogueNodes/assets/38583283/db5e777b-ef55-47ed-8e05-0eccb3c3626c)

- Go to your project's settings > Plugins, and click on enable on the entry for Dialogue Nodes.

![Enable plugin in project settings](https://github.com/nagidev/DialogueNodes/assets/38583283/16adb110-7339-4bc7-a7fb-48154e38f461)

- You should start seeing the **Dialogue Nodes** tab in your editor.

![Dialogue Nodes tab](https://github.com/nagidev/DialogueNodes/assets/38583283/6d3fe057-0486-41b4-8dde-0441b212b204)

- Done!

### Install From Github
In case you want to try out the unpublished feature, or Godot's AssetLib is not loading for you, installing from Github is also an option.
- Open https://github.com/nagidev/DialogueNodes in your web browser.
- Follow the official Godot documentation for downloading and installing the addon https://docs.godotengine.org/en/stable/tutorials/plugins/editor/installing_plugins.html

_⚠️ Note: If you're working with Godot 3.x, download from https://github.com/nagidev/DialogueNodes/tree/godot-3_
- Click on the Import... button in the assetlib and select the zip file downloaded from the Github page.
![image](https://github.com/nagidev/DialogueNodes/assets/38583283/f0bc090a-8c2e-420e-b27a-77a705989a81)

- Follow the reset of the installation like you would in the instructions above.
- Done!

## Examples
The plugin comes with a few examples to demonstrate the usage of the various features of Dialogue Nodes. You can go to the Dialogue Nodes tab, click File > Open... > Select one of the Example... files. (Please do not try to open `res://examples/Characters.tres` as it is a `Character` file not a `DialogueData` file).

_⚠️ Note: The localization example only works when `project.godot` is copied into your project. However, this is not recommended as this would mean replacing your projects old settings. If you want to try out the example, I recommend cloning Dialogue Nodes as a project of its own with all the files intact._