
Here is the visualization of all `ravu-r3` and `ravu-r4` convolution kernels grouped by `(angle, strength, coherence)` keys.

Red represents negative weights, blue represents positive weights, white represents a weight of zero value. All weights are normalized and sigmoidized.

There are 24 columns, from `angle=0` to `angle=23`, means the `direction of main gradient contributor`.

There are 21 rows, divided into three row groups, from `coherence=0` to `coherence=2`, means the similarity between `strength of second gradient contributor` and `strength of main gradient contributor`.

Each row group is then divided into 9 rows, from `strength=0` to `strength=8`, means `strength of main gradient contributor`.

## RAVU r3 kernels

~~~glsl
//!DESC RAVU r3 visualizer
//!HOOK MAIN
//!BIND HOOKED
//!BIND ravu_lut3
//!WIDTH 144
//!HEIGHT 162

const int radius = 3;
const int quant_angle = 24;
const int quant_strength = 9;
const int quant_coherence = 3;

const int n = radius * 2;
const int width = quant_angle * n; // 144
const int height = quant_strength * quant_coherence * n; // 162

const vec4 red = vec4(1.0, 0.0, 0.0, 0.0);
const vec4 blue = vec4(0.0, 0.0, 1.0, 0.0);
const vec4 white = vec4(1.0, 1.0, 1.0, 0.0);

vec4 hook() {
    ivec2 pos = ivec2(floor(HOOKED_pos * vec2(float(width), float(height))));
    int angle = pos.x / n;
    int coherence = pos.y / n / quant_strength;
    int strength = pos.y / n % quant_strength;
    int id = (pos.x % n) * n + (pos.y % n);
    float w = texelFetch(ravu_lut3, ivec2(id / 4, (angle * quant_strength + strength) * quant_coherence + coherence), 0)[id % 4];
    w *= n * n;
    w = w / (1 + abs(w));
    if (w < 0) {
        w = -w;
        return mix(white, red, vec4(w));
    }
    return mix(white, blue, vec4(w));
}
~~~
![ravu-r3-vis](pics/ravu-r3-vis.png)

## RAVU r4 kernels

~~~glsl
//!DESC RAVU r4 visualizer
//!HOOK MAIN
//!BIND HOOKED
//!BIND ravu_lut4
//!WIDTH 192
//!HEIGHT 216

const int radius = 4;
const int quant_angle = 24;
const int quant_strength = 9;
const int quant_coherence = 3;

const int n = radius * 2;
const int width = quant_angle * n; // 192
const int height = quant_strength * quant_coherence * n; // 216

const vec4 red = vec4(1.0, 0.0, 0.0, 0.0);
const vec4 blue = vec4(0.0, 0.0, 1.0, 0.0);
const vec4 white = vec4(1.0, 1.0, 1.0, 0.0);

vec4 hook() {
    ivec2 pos = ivec2(floor(HOOKED_pos * vec2(float(width), float(height))));
    int angle = pos.x / n;
    int coherence = pos.y / n / quant_strength;
    int strength = pos.y / n % quant_strength;
    int id = (pos.x % n) * n + (pos.y % n);
    float w = texelFetch(ravu_lut4, ivec2(id / 4, (angle * quant_strength + strength) * quant_coherence + coherence), 0)[id % 4];
    w *= n * n;
    w = w / (1 + abs(w));
    if (w < 0) {
        w = -w;
        return mix(white, red, vec4(w));
    }
    return mix(white, blue, vec4(w));
}
~~~
![ravu-r4-vis](pics/ravu-r4-vis.png)
