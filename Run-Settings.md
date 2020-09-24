In case you have [non-convex](https://www.matematica.pt/en/faq/convex-polygon.php) shape please use the following settings =  PixelCounting method:

![Settings](https://user-images.githubusercontent.com/26113670/92467802-1d91be80-f1ca-11ea-817c-d7cb7507e346.png)

https://unmethours.com/question/47154/can-i-ignore-the-severe-non-convex-determineshadowingcombinations-warning-when-using-pixelcounting/

_Use of the PixelCounting method requires some overhead in passing instructions between the CPU and the GPU. For low numbers of shading surfaces (less than about 200 for most hardware), PolygonClipping requires less runtime than PixelCounting. However, PixelCounting runtime scales significantly better at higher numbers of shading surfaces._


_Some computers have multiple GPUs. In this case, the highest performance GPU is not always used by default. You may want to select which GPU is used when running EnergyPlus by setting the graphics performance preferences on your computer._

![hardware set up ](https://user-images.githubusercontent.com/26113670/92468087-8842fa00-f1ca-11ea-8e98-ec3b14365898.png)


currently, ignore this warning - will be fixed in next OS release
https://user-images.githubusercontent.com/26113670/94119455-d866c100-fe46-11ea-8952-a69498225011.png