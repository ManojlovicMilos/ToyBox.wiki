Extended from DrawObject

Inherited by Sprite

Inherited by Tile

### Index : number
Currently used image from collection.
Collection can be either SpriteSet or TileCollection

### Images : string[]
Paths to used images in currently active collection.

### NormalMaps : string[]
Paths to used images currently used as normal maps.

### AmbientColor : Color
Minimal color intensity for this object.
For more info check Phong model.

### Sampling : ImageObjectSamplingType
Way image is used as texture.
For more info check Sampling.

### Material : ImageObjectMaterialType
Type of material used for drawing this object.
Default - Unlit basic drawing.
Lit - Basic lit object. You need lights for this to work.
NormalLit - Like Lit, but using normal maps.
For more info check Normal Mapping.
Custom - Assemble materail from pre-existing MaterialNodes.
You will be using CustomMaterial for this one.
Shader - Write your own shaders.
You will be using CustomShader for this one.

### CustomMaterial : Material
Material used when you set Material type to Custom.

### CustomShader : any
Shader used when you set Material type to Shader.
Formed as { Vertex : [ Your Vertex Shader string ], Fragment : [ Your Fragment Shader string ] }.
Constructor ( Old [Optional] : ImageObject )

### Copy : Function ( )
Creates new instance that is exact copy.
Returns ImageObject. 