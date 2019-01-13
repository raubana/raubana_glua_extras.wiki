The file, raub_perlin_noise.lua, adds a new class called PERLIN_NOISE_GEN for generating perlin noise. You can learn more about perlin noise [here](https://en.wikipedia.org/wiki/Perlin_noise).

Each instance of this class can have its own unique seed value, so each instance will create its own pattern.

***

# PERLIN_NOISE_GEN:create
SHARED PERLIN_NOISE_GEN:create( speed, persistence, octaves, [seed] )
## Description
This creates a new instance of the PERLIN_NOISE_GEN class. You can specify the seed or leave the argument blank, in which case a seed will be randomly generated.

Please bear in mind that generating perlin noise with this class can be expensive, and will get more expensive with each additional octave. It is recommended that, if you're generate perlin noise in real time, you do so sparingly.
## Arguments
* speed : Number
* persistence : Number
* octaves : Number
* [seed] : Number
## Returns
* gen : PERLIN_NOISE_GEN

***

# PERLIN_NOISE_GEN:GenPerlinNoise
SHARED PERLIN_NOISE_GEN:GenPerlinNoise( x )
## Description
This generates a perlin noise value from 0 to 1 for the given value X. Usually X will be an absolute time or displacement value.
## Arguments
* x : Number
## Returns
* result : Number