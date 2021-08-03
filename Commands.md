There are three commands available for operators in Roots 3.1.

## Ritual

`/ritual <ritual_name>` will create a ritual pyre and populate it with the ingredients to start the relevant ritual.

Additionally, it will spawn any required standing stones or runed pillars.

Note: It will not create additional blocks (such as catalyst plates) for some rituals.

## Staff

`/staff <spell_name>` will attempt to add the named spell to your currently held item, if it is a staff, or it will create a new staff with that spell in it. All modifiers will be enabled for the spell.

## Roots

The main command, `/roots`, is divided into multiple sections.

### Book

`/roots book` will provide you with a copy of the Roots guide book, recursively granting you all of the advancements required to complete quests, and then clearing all notifications of advancement gains.

### Grove Stone Activation

`/roots activate` will activate all nearby grove stones which aren't currently activated.

### Rituals

`/roots rituals` will output to `roots.log` a list of rituals, whether or not they are disabled, and then a complete list of properties, their types, descriptions, default values and current values.

### Spells

`/roots spells` will output to `roots.log` a list of spells, whether or not they are disabled, and then a complete list of properties, their types, descriptions, default values and current values.

### Growables

`/roots growables` will output to `roots.log` a list of growable blocks that are considered eligible targets for growth infusion. These values can be used to determine if values should be added to the configurable black list.

### Library

By default, `/roots library` will print out the current state of your spell library.

It will first list obtained spells, and then list unobtained spells.

#### Fill

`/roots library fill` or `/roots library all` will automatically insert all spells into your spell library. 

#### Clear

`/roots library clear` or `/roots library kill` will clear your library completely.

### Slave

`/roots slave` will attempt to convert the entity you are currently targeting into a zombie slave, using the same process that the Geas spell uses to convert slaves.

### Modifiers

`/roots modifiers` will output a list of translation keys for each registered modifier of each spell in the registry.