# GDScript Basics
* see basics [here](https://docs.godotengine.org/fr/stable/getting_started/scripting/gdscript/gdscript_basics.html)

# Variables et objets

## Match
[match documentation](https://docs.godotengine.org/fr/stable/tutorials/scripting/gdscript/gdscript_basics.html?highlight=match%20case#match)
Marche comme un switch case dans python

## Enumerations
[tuto enum](https://victorkarp.com/how-to-use-enums-in-the-godot-engine/)

`enum CharacterClass {`
  `FIGHTER,`
  `ROGUE,`
  `MAGE,`
`}`

Dans cet exemple `CharacterClass` peut prendre la valeur `FIGHTER`, `ROGUE` ou `MAGE`

`var character_class = CharacterClass.FIGHTER`

Ici on assigne la classe `FIGHTER` a l'objet.

`print(character_class)` donneras un `int` (ici `0`)