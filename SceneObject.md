# SceneObject
Inherited by DrawObject
Inherited by SoundObject

### ID : string
Unique identifier for object.
Not changeable.

### Name : string
Name of object.

### Type : SceneObjectType
Type of object.

### Events : EventPackage
Events manager.
Check EventPackage for more info and supported events.

### Data : Object ( used as dictionary )
Metadata.
Constructor ( Old [Optional] : SceneObject )

### Copy : Function ( )
Creates new instance that is exact copy.
Returns SceneObject.
