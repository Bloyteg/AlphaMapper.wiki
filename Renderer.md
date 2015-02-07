# Renderer

The AlphaMapper Renderer is a process that takes in a work unit and produces a rendered map tile for that work unit.  A work unit is composed of **TODO:** *Figure out the size of a work unit* cells of property, plus some out-of-view cells which are used for rendering shadows that may be cast from neighboring tiles.

## Rendering Pipeline
**TODO:** Write about the render pipeline being used.

### Shader Details

**TODO:** Write about the shader and material system.

```hlsl
struct Material {
    float4 color; //ARGB, A is opacity
    float2 surface; //X is Ambient, Y is diffuse
    uint textureId;
    uint maskId;
    uint samplerId; //0 is repeat, 1 is mirror, 2 is clamp
    uint lightingModelId; //0 is facet, 1 is vertex
}

struct VS_Input {

}
```

## Work Units

**TODO:** Write about work units.