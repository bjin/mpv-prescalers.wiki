*This page is outdated, and won't be updated anymore. There is a [third party evaluation](https://artoriuz.github.io/mpv_upscaling.html) available.*

Built-in scalers are modified to match offset introduced by RAVU and NNEDI3.

## Original

    hires.png
![](pics/hires.png)

    lowres.png
![](pics/lowres.png)

## Prescalers

    --opengl-shader nnedi3-nns32-win8x4-yuv.hook --vf-add format=fmt=yuv444p16
![](pics/nnedi3-nns32-win8x4.png)

    --opengl-shader ravu-r2-rgb.hook
![](pics/ravu-r2.png)

    --opengl-shader ravu-r3-rgb.hook
![](pics/ravu-r3.png)

    --opengl-shader ravu-r4-rgb.hook
![](pics/ravu-r4.png)

    --opengl-shader ravu-r3-rgb-smoothtest1.hook
![](pics/ravu-r3-smoothtest1.png)

    --opengl-shader ravu-r3-rgb-smoothtest2.hook
![](pics/ravu-r3-smoothtest2.png)

## Scalers

    --scale=nearest
![nearest](pics/nearest.png)

    --scale=spline36
![spline36](pics/spline36.png)

    --scale=haasnsoft
![haasnsoft](pics/haasnsoft.png)

    --scale=ewa_lanczos
![ewa_lanczos](pics/ewa_lanczos.png)

    --scale=ewa_lanczossharp
![ewa_lanczossharp](pics/ewa_lanczossharp.png)

## Disclaimer

Pictures in this page are copyrighted material. The wiki page creator believes
that use of them for research purpose could be considered as fair use. The
original copyright holder have all rights reserved.

