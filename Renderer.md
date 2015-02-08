# Renderer

The AlphaMapper Renderer is a process that takes in a work unit and produces a rendered map tile for that work unit.  A work unit is composed of **TODO:** *Figure out the size of a work unit* cells of property, plus some out-of-view cells which are used for rendering shadows that may be cast from neighboring tiles.

## Rendering Pipeline
**TODO:** Write about the render pipeline being used.

### Shader Details

**TODO:** Write about the shader and material system.

```hlsl
struct Material {
    float4 color;      //ARGB, A is opacity
    float2 surface;    //X is Ambient, Y is diffuse
    uint textureData;  //See below
    uint materialData; //See below
}

struct VS_Input {
    float3 position : POSITION;
    float4 normal : NORMAL;
    float2 uv : TEXCOORD0;
    float4x4 worldMatrix : TRANSFORM;
    Material material : MATERIAL;
}
```

`textureData` packs information about the textures of a material.  
* textureId : bits 0-15
* maskId : bits 16-31

`materialData` packs information about the properties of a material.
* textureMode : bits 0-1
    * 0 is no texture, 1 is texture, 2 is texture and mask
* blendColor : bit 2
    * Determines if the texture color should be blended with the surface color
* textureSampler : bits 3-4
    * 0 is wrap, 1 is mirror, 2 is clamp
* shadingMode : bits 5
    * 0 is smooth, 1 is flat shading

## Work Units

**TODO:** Write about work units.