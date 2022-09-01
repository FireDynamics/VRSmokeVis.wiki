## Current implementation

### [Preprocessing](preprocessing)

### [Loading data](Loading-data)

### [Config](config)

### [Removing a simulation in the editor](Removing-a-simulation-in-the-editor)

### [Smoke visualization](Smoke-Rendering)

### [Obstruction visualization](Obstruction-Visualization)

## Next steps
### 1. VR-support
The engine offers built-in VR support that we utilize in the project. It is based on the OpenXR standard, which allows writing generalized code for all head mounted displays (HMDs).

### 2. Optimization
The code still has to be benchmarked and profiled. [Measuring the performance](../issues/27) will show whether the code still needs to be optimized further (e.g. [the raymarching](Smoke-Rendering)) or not.

### 3. Validation
[Especially of the smoke](../issues/9), as we try to emulate realistic situations where visibility (and therefore also darkness) play a major role.

### 4. Dynamic Lighting
Due to the nature of the implementation, the engine's lighting is completely separate from the smoke visualization. The light sources do not influence the smoke and vice versa, which results in rooms full of smoke still being as bright as without any smoke. [Light sources therefore should be dimmed](../issues/4) depending on the amount of smoke that covers them. This could be done in a relatively simple fashion, by just probing the smoke volumes from the light source in some fixed directions and pre-calculating the static change of brightness every frame to dim the light over time.

### 5. Visualize flame
There are [built-in ways](../issues/19) to visualize fire/flames in the engine, so we just have to extract information about the heat source by cutting off the heat-release-rate at a specific threshold and use the remaining cells as indication of flames.

### 6. VR-UI
The [UI in the VR](../issues/34) has to be fully accessible with VR controllers and should not be a simple HUD. Instead, there have to be other options to control the simulation. There is a basic VR UI implemented already, but the functionality does not yet cover everything of the regular UI.

### 7. Deployment
This includes [CI/CD pipelines](../issues/26) to run automated tests as well as static code analysis. We will also have to check for compatibility with different systems (Windows, Unix, Mac, etc.), GPUs (Amd, Nvidia, etc.) and HMDs (Oculus, Vive, etc.).
