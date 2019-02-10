# DrawObject
Extended from SceneObject

Inherited by ImageObject

### Modified : boolean
Does object need to reload entirely.
Use with caution. Might cause low performance if used too often.

### Fixed : boolean
Fixed object is stationary.
Determines if Scene Transformations Translation apply to this object.
Used for UI Huds, centered characters and such.

### Active : boolean
If active object currently affects scene drawing ( appears in it, lights it ).

### Paint : Color
Color in which drawn object will be painted.

### DrawType : DrawObjectType
Type of drawn object.
Different from Type, as it determines sub-type of DrawObject.

### Trans : Transformation
DrawObject Transformation.
Scaling, Location and Rotation.

### Constructor ( Old [Optional] : DrawObject )

### Copy : Function ( )
Creates new instance that is exact copy.
Returns DrawObject.
