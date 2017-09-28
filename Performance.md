Tests are performed with GTX 960 on Linux, with nvidia 384.69 driver. The sum of all rendering passes used to double prescaling luma plane of a full HD video (`1920x1080`in `YUV` format) to 4K (`3840x2160`) is used as rendering time below.

## Results

Shader | Rendering time
:--- | ---:
gather/nnedi3-nns16-win8x4.hook | 8.6ms
compute/nnedi3-nns16-win8x4.hook | 8.3ms
gather/nnedi3-nns32-win8x4.hook | 17.1ms
compute/nnedi3-nns32-win8x4.hook | 16.1ms
gather/nnedi3-nns64-win8x4.hook | 33.4ms
compute/nnedi3-nns64-win8x4.hook | 31.7ms
gather/ravu-r2.hook | 2.2ms
gather/ravu-r3.hook | 2.9ms
gather/ravu-r4.hook | 4.2ms
compute/ravu-r4.hook | 4.0ms
gather/ravu-lite-r2.hook | 0.9ms
gather/ravu-lite-r3.hook | 1.4ms
gather/ravu-lite-r4.hook | 2.0ms
compute/ravu-lite-r4.hook | 2.1ms
superxbr.hook (Unoptimized) | 3.9ms
