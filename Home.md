### Current implementation



### Next steps
#### 1. VR-support
The engine offers built-in VR support that we utilize in the project. It is based on the OpenXR standard, which allows writing generalized code for all head mounted displays (HMDs).

#### 2. Optimization
The code still has to be benchmarked and profiled. Measuring the performance will show whether the code still needs to be optimized further (e.g. [the raymarching](smoke-rendering)) or not.

#### 3. Validation
besonders des Rauches

#### 4. Dynamic Lighting
also das automatische proben der Volumes, um das Licht im Verlauf der Zeit entsprechend zu dimmen

#### 5. Visualize flame
There are [built-in ways](../issues/19) to visualize fire/flames in the engine, so we just have to extract information about the heat source by cutting off the heat-release-rate at a specific threshold and use the remaining cells as indication of flames.

#### 6. VR-UI
The UI in the VR has to be accessible with VR controllers and should not be a simple HUD. Instead, there have to be other options to control the simulation.

#### 7. Deployment
This includes CI/CD pipelines to run automated tests as well as static code analysis. We will also have to check for compatibility with different systems (Windows, Unix, Mac, etc.), GPUs (Amd, Nvidia, etc.) and HMDs (Oculus, Vive, etc.).
