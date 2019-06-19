Ayataka is the model converter for Usagi, it was designed to be able to handle a wide variety of model formats and convert them to a common type.  

It is the oldest tool in Usagi, and whilst it has been updated to use the protocol buffer files it is dependent on building the game first. 

Ayataka produces both the renderable data and the collision data.  
As any entity definition including a model automatically creates sub entities for all of the bones in a model ayataka should convert all models before processing these hierarchies (not presently the case and is causing dependency issues). It exports the bone hierarchy as an xml so that regardless of the model format the same data format is available for bones.  

Currently only FBX is supported (we hope to add gltf support shortly), and the FBX SDK must to installed to make use of it.  

Ayataka is also responsible for exporting material definitions which can be found in Data/CustomFX:

FBXDefault.yml  
```yaml
Shader:
  name: "ModelFBXDefault"
  deferred: "ModelFBXDefaultDeferred"
  shadow: "ModelFBXDefaultDepth"
  omniShadow: "ModelFBXDefaultOmniDepth"

Attributes:
  - { index: 0, hint: "position" }
  - { index: 1, hint: "normal" }
  - { index: 2, hint: "tangent" }
  - { index: 10, hint: "binormal" }
  - { index: 3, hint: "blendindex" }
  - { index: 4, hint: "blendweight" }
  - { index: 5, hint: "color" }
  - { index: 6, hint: "uv0" }
  - { index: 7, hint: "uv1" }
  - { index: 8, hint: "uv2" }
  - { index: 9, hint: "uv3" }

Samplers:
  - { index: 0, hint: "DiffuseColor" }
  - { index: 1, hint: "NormalMap" }
  - { index: 2, hint: "EmissiveFactor" }
  - { index: 3, hint: "SpecularColor" }
  - { index: 4, hint: "Reflection" }

ConstantDefs:
  - name: Material
    Variables:
      - { type: mat3x4, name: mTexMatrix,     count: 4 }
      - { type: int,    name: iBoneCount,     default: 0 }              
      - { type: bool,   name: bBumpMap,       default: false }
  - name: Material1
    Variables:
      - { type: vec4,   name: emission,       count: 1 }  # 0
      - { type: vec4,   name: diffuse,        count: 1 }  # 16
      - { type: vec4,   name: specular,       count: 1 }  # 32
      - { type: float,  name: reflectionfactor, count: 1 } # 48
      - { type: float,  name: specularpow,    count: 1, default: 10.0 } # 52
      - { type: float,  name: alpha,          count: 1, default: 1.0 } # 56
      - { type: bool,   name: bDiffuseMap,    default: false } # 60
      - { type: bool,   name: bBumpMap,       default: false } # 64
      - { type: bool,   name: bSpecMap,       default: false } # 68
      - { type: bool,   name: bEmissiveMap,   default: false } # 72            
      - { type: bool,   name: bReflectionMap, default: false } # 76
```

There are four entries for shader, name, deferred, shadow and omnishadow, these reference FX files in Data\Effects. Often they will be the same effect but with different defines.  You must manually list the attributes, samplers and material constant buffers so that they match the glsl files the fx file references. Really we should be parsing the glsl files and automatically extracting this information (but given we had only a month to port to switch it's a miracle we had any kind of effect system in place).  

```glsl
BUFFER_LAYOUT(1,  UBO_MATERIAL_ID) uniform Material
{
	// Materials
	mat3x4	mTexMatrix[4];
	int 	iBoneCount;
	bool	bBumpMap;

} uVSMaterial;
```

As you can see the constant buffer in vertex shader perfectly matches the one in the effect definition file (in both name and members). The attribute bindings and constants in the pixel shader must also match. Currently they must always be ordered as this and you can only have 1 VS and 1 PS constant set, and at the same bindings.  

Any model exporter must specify which material defintion it is based on (for example the FBX exporter is hard coded to FBXDefault, previously we used a middleware format which had a model editor, allowing custom data such as an override material to be baked into the format). It must then set the variables for each material within the model. 

These variables can also be overridden at runtime.