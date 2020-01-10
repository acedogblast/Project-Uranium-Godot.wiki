This page explains the basic usage of the dialogue system

## Setup

The dialogue system is a singleton/autoload. To use it, you probably want your scene to be connected to these two signals:

```python
func _ready():
	...
	DialogueSystem.connect("dialogue_start", self, "pause_scene")
	DialogueSystem.connect("dialogue_end", self, "resume_scene")
```

These two signals *(`dialogue_start` and `dialogue_end`)* are called when a piece of dialogue was started or has ended, respectively. Typically, you'll want to pause some game logic while a dialogue is active, and resume it once it's done. For that, you can connect these signals to methods in your script *(in this example, they are respectively `pause_scene` and `resume_scene`)*, to accomplish that.

**Don't forget to unregister these signals once the scene is unloaded/finished:**

```python
func _exit_tree():
	...
	DialogueSystem.disconnect("dialogue_start", self, "pause_scene")
	DialogueSystem.disconnect("dialogue_end", self, "resume_scene")
```

## Start Dialogue

To start a dialogue, just call the method:

```python
	DialogueSystem.start_dialog("This is a piece of dialogue!")
```

You can supply a string, or a key:

```python
	DialogueSystem.start_dialog("INTERACT_MOKITOWN_HOUSE_TV")
```

The keys are used in the localization files. You can use simple, normal text for debugging purposes, but once you're ready to publish your work, you should add your string to the localization files. You can find more info in the **Localization Files** section.

## Dialogue Sequences

Sometimes, you want to show several pieces of dialogue at once *(such as in a cutscene, or when talking to an NPC)*. It's cumbersome to call the same method for every dialogue string, so we developed a system to avoid that.

Suppose you have the following dialogue sequence:

```
NPC_TRAINER_D1
NPC_TRAINER_D2
NPC_TRAINER_D3
NPC_TRAINER_D4
NPC_TRAINER_D5
```

You can call the following methods:

```python
func start_npc_trainer_dialogue():
	...
	DialogueSystem.set_dialogue_sequence("NPC_TRAINER_D")
	for i in range(5):
		DialogueSystem.next_dialogue()
```

This sets the dialogue system to use a sequence, titled `NPC_TRAINER_D`. For every call to `next_dialogue`, the dialogue system fetches `NPC_TRAINER_D1` and increments the counter. All you need to do now is call `next_dialogue` repeatedly until it's over.

There's also another way to use this, through the usage of signals:

```gdscript
func start_npc_trainer_dialogue():
	...
	DialogueSystem.set_dialogue_sequence("NPC_TRAINER_D")
	DialogueSystem.start_dialogue_sequence()
	yield(DialogueSystem, "dialogue_sequence_end")
```

Since `dialogue_sequence_end` is triggered at the end of a sequence, you can yield to wait for a sequence to be over, instead of having to iterate `next_dialogue` the number of times you need.

## Localization files

The dialogue system fetches strings from localization files, in **.PO** *(gettext)* format. For your text to be properly localized, you need to add your strings to these files, and create keys to reference them.

These files are located under the `Dialogue` folder. In it, you'll find a `Generated` folder with the localized files, and some `.pot` files, which are the template localization files. You register your keys in the template files, and later run some commands to update the localization files.

More info on this will be written later...

## Rich text and events

Text can have customization in two forms:

- **Rich Text** - Change the aspect of the text, such as color, font, etc...
- **Events** - Events can happen during text flow, such as changes in speed, waits, choices, etc...

Both of these features have been coded with Pókemon Essentials syntax, for easier portability of the current text. The general cheatsheet can be read [here](https://essentialsdocs.fandom.com/wiki/Messages). However, there are some changes:

More info on this will be written later...

## Documentation

More info on this will be written later...