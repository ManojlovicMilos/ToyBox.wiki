
# Scene
Inherited by Scene2D

### ID : string
Unique identifier for object.
Not changeable.

### Name : string
Name of object.

### Type : SceneType
Scene2D is only supported type.
Type of scene.

### BackColor : Color
Starting color of canvas.

### Events : EventPackage
Events manager.
Check EventPackage for more info and supported events.

### Objects : SceneObject[]
List of SceneObject used in this scene.
Cannot be edited manualy. Use methods AddSceneObject and RemoveSceneObject instead.

### Data : Object ( used as dictionary )
Metadata.
Can be used for anything you need.
Constructor ( Old [Optional] : Scene )

### Copy : Function ( )
Creates new instance that is exact copy.
Returns Scene.

### AddSceneObject : Function ( Object : SceneObject )
Adds SceneObject to this Scenes list of used objects.
Can be later accesed from Data by SceneObject Name as key.

### RemoveSceneObject : Function ( Object : SceneObject )
Removes SceneObject from this Scenes list of used objects.

### GetObjectsWithData : Function ( Key : string, Data [Optional] : any )
Finds all SceneObjects that have set Key in their Data.
If Data is sent this method returns only objects which Key value equals Data.
Returns SceneObject[]
