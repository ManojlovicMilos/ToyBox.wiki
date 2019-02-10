
# Game

### Name : string
Name of object.

### Scenes : Scene[]
List of scenes in this game.
Cannot be extended manualy. Use method AddScene instead.

### Assets : SceneObject[]
List of SceneObjects shared betwen the Scenes.

### Data : Object ( used as dictionary )
Metadata.
Can be used for anything you need.
Constructor ( Name : string )

### Copy : Function ( )
Creates new instance that is exact copy.
Returns Game.

### AddScene : Function ( Object : SceneObject )
Adds Scene to this Game list of Scenes.
Can be later accesed from Data by Scene Name as key.

[Return to Home](https://github.com/ManojlovicMilos/ToyBox/wiki/Home)
