In FDS smoke data is available as 3-dimensional grid data with different quantities such as soot density or temperature.  
For our needs, soot density will be sufficient, as we can use it to apply the [Beer-Lambert-Law](https://en.wikipedia.org/wiki/Beer%E2%80%93Lambert_law) to model the smoke inside the engine.  

The process of getting the data into the engine is described in [a separate chapter](data-workflow).  
After loading the data into the engine, the 3-dimensional raw data array is first transformed and then used to generate a so called VolumeTexture which is Unreal's way of storing 3-dimensional textures. VolumeTextures store multiple slices (2D textures) above each other to form a 3D structure that is not continuous in all three dimensions, but can be indexed 3-dimensionally (discretely) and even sampled 3D (continuous by interpolating values).  
During the import process, a transformation is applied on all values to save computation at runtime. The equation of the Beer-Lambert-Law can be transformed in a way that lets us precompute some values, for more information either look at the implementation in [ImportUtilities.cpp](../blob/master/Source/VRSmokeVis/Private/Util/ImportUtilities.cpp#L84) or talk to [Kristian Börger](https://www.fz-juelich.de/ias/ias-7/EN/AboutUs/Staff/Current/Boerger_Kristian/_node.html).  

For the sake of performance and flexibility, we decided to implement a custom raymarching solution based on an existing solution that is available on [github](https://github.com/tommybazar/TBRaymarchProject) and improved the appearance of the smoke using other sources such as a [blog entry on shaderbits.com](https://shaderbits.com/blog/creating-volumetric-ray-marcher).  

There have been many attempts to implement volumetric smoke or clouds which might also be interesting, e.g. [github.com/slsdo/volumetric.cloud](https://github.com/slsdo/volumetric-cloud/blob/master/VolumetricClouds/RayMarch.h).  




[#22](../issues/22)