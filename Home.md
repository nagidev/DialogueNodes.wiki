# Dialogue Nodes - Documentation
_⚠️ Note: Dialogue Nodes v1.0 is in beta phase. There may be bugs in the plugin. While the risk is low, it is advised to keep a backup of your game project or use a VCS to revert any damage that the plugin may cause._

## Introduction
Dialogue Nodes is an plugin made for the Godot game engine to assist in the creation of branching dialogues and display the dialogues in your games. The plugin adds a new editor tab which you would use for creating, editing and testing your dialogues. Additionally, the plugin also introduces a new Node: DialogueBox, which you can add to your scene to display dialogues in your game. The focus of this plugin is to keep the process of adding dialogues to your game as intuitive, simple and straightforward as can be.

## Installation And Setup
### Install From the AssetLib
The easiest way to install Dialogue Nodes is using the AssetLib within the Godot engine.
- With your game project open in Godot, open the AssetLib and search for "Dialogue Nodes".

![Search for Dialogue Nodes](https://github.com/nagidev/DialogueNodes/assets/38583283/f5b6cba0-38a1-4a4e-91fe-ddbc655edf89)

- Select **Dialogue Nodes** by Nagi, and click the download button.

![Click download](https://github.com/nagidev/DialogueNodes/assets/38583283/bc644f22-4235-44e4-a080-3ef2f5fb0aed)

- In the next step, deselect all the folders except the `dialogue_nodes` folder. Additionally, you may select the examples folder as well in case you want to explore a set of ready-made dialogue files.

![Select the dialogue_nodes folder](https://github.com/nagidev/DialogueNodes/assets/38583283/b7f33b5b-d7b7-4608-9e73-46b93e09ca1b)

- You should see a popup stating "Dialogue Nodes was installed successfully".

![Installation success](https://github.com/nagidev/DialogueNodes/assets/38583283/b2420a06-f0bf-4c4f-9d6c-1047eb9e5f06)

- Go to your project's settings > Plugins, and click on enable on the entry for Dialogue Nodes.

![Enable plugin in project settings](https://github.com/nagidev/DialogueNodes/assets/38583283/61102b07-df06-4bd8-8a7d-dd0fd852b427)

- You should start seeing the **Dialogue Nodes** tab in your editor.

![Dialogue Nodes tab](https://github.com/nagidev/DialogueNodes/assets/38583283/6d3fe057-0486-41b4-8dde-0441b212b204)

- Done!

### Install From Github
- Open https://github.com/nagidev/DialogueNodes in your web browser.
- Follow the official Godot documentation for downloading and installing the addon https://docs.godotengine.org/en/stable/tutorials/plugins/editor/installing_plugins.html

_⚠️ Note: If you're working with Godot 3.x, download from https://github.com/nagidev/DialogueNodes/tree/godot-3_
- Copy the `addons` folder from the download to your project's root project.
- If you want to explore the ready-made examples, copy the `examples` folder as well.
- After enabling the plugin from the project settings, you should start setting the "Dialogue Nodes" tab in your editor.
![image](https://github.com/nagidev/DialogueNodes/assets/38583283/6d3fe057-0486-41b4-8dde-0441b212b204)
- Done!

## Examples
The plugin comes with a few examples to demonstrate the usage of the various features of Dialogue Nodes. You can go to the Dialogue Nodes tab, click File > Open... > Select one of the Example... files. (Please do not try to open `res://examples/Characters.tres` as it is a `Character` file not a `DialogueData` file).

_⚠️ Note: The localization example only works when `project.godot` is copied into your project. However, this is not recommended as this would mean replacing your projects old settings. If you want to try out the example, I recommend cloning Dialogue Nodes as a project of its own with all the files intact._