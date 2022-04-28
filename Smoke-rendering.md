In FDS smoke data is available as 3-dimensional grid data with different quantities such as soot density or temperature.  
For our needs, soot density will be sufficient as we can use it to apply the [Beer-Lamber-Law](https://en.wikipedia.org/wiki/Beer%E2%80%93Lambert_law) to model the smoke inside the engine.  


For the sake of performance and flexibility, we decided to implement a custom raymarching solution based on an existing solution that is available on [github](https://github.com/tommybazar/TBRaymarchProject) and improved the appearance of the smoke using other sources such as a [blog entry on shaderbits.com](https://shaderbits.com/blog/creating-volumetric-ray-marcher).  

There have been many attempts to implement volumetric smoke or clouds which might also be interesting, e.g. [github.com/slsdo/volumetric.cloud](https://github.com/slsdo/volumetric-cloud/blob/master/VolumetricClouds/RayMarch.h).  




[#22](../issues/22)