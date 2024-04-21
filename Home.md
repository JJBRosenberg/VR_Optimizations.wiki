Welcome to the VR_Optimizations wiki!
Welcome to the AdvancedToolsVRProject wiki!

I am testing various optimizations in VR. I have created various tools for the tester to use during testing.

# Test conditions


I have a camera set to a move along a specific dolly path to give a standardized simulation to test various VR camera scenarios. It involves various optimizations such as using Level of detail, baked lighting and quality settings. 

Two videos are taken. The reference video is used for SSIM video comparison. This is just a recording of the VR view while going through play mode (when it reaches the end play mode is programmatically ended). 

The second video is the time reference video. It records the game view and profiler to see what major spikes in FPS drops correlates with in the scene.

Finally, I take three screenshots of the profiler to see how it averages out too. The first screenshot is after the reference video the second screenshot is of the time reference video and the third screenshot is without any recording software using resources. 

Hardware used. 

Two laptops. One (referred to as a 'good computer') has an AMD Ryzen 9 7945HX, 32 GB of 5200mhz DDR5 RAM, RTX 4080. One (reffered to as 'bad laptop') has a gtx 1060 and i7 8750
Virtual Reality headset. I am using an original HTC Vive.






# Different test Scenarios

## Control Test: This test is to get the ideal image with the worst FPS. All optimizations are set to their most expensive (NOLod Tree, No Occlusion, Ultra quality)

## Individual Tests: These tests are to measure the impact of one optimization to see what impact it will have.

### Occlusion Camera Test: Uses the camera with Occlusion enabled.

### Level Of Detail Tree Test: Tests the scene with the same of number of Trees as the control but with Non-LOD trees.

### Quality Preset Test: Tests the scene with each of the quality presets from the Quality Manager.

### Lighting Test: Tests the scene using baked and real-time lights. The same number of lights in the same position using the same intensity.

## Combined Tests: These tests implement at least two optimizations to see how they interact with each other.

### Occlusion and LOD Test: Testing Occlusion cameras and LOD trees.



# Tree Manager

The Tree Manager is responsible for creating and removing trees.

<img width="262" alt="TreeManager" src="https://github.com/JJBRosenberg/AdvancedToolsVRProject/assets/85509521/78c7a44d-018b-429f-9029-ba4d1f2a7e23">

Allows me to control how many trees I want to spawn. It will generate trees with and without Level of Detail enabled in the same positions to compare for testing.


# Light Manager
The Light Manager is responsible for creating, toggling, modifying, baking and removing lights. 
<img width="424" alt="image" src="https://github.com/JJBRosenberg/AdvancedToolsVRProject/assets/85509521/9ce04fb9-29a1-4641-9647-bb41ffd1a556">

# Camera Manager
The Camera Manager is responsible for the speed and position of the camera along the dolly track during runtime
<img width="422" alt="image" src="https://github.com/JJBRosenberg/AdvancedToolsVRProject/assets/85509521/4f0b514c-d407-4751-9df7-30d5cb00c8f9">

# Quality Manager
The Quality Manager allows you to select the quality settings in editor mode.
<img width="422" alt="image" src="https://github.com/JJBRosenberg/AdvancedToolsVRProject/assets/85509521/0d5063c2-6641-4b74-8442-23ffbe6792ee">


Control Test.
<img width="1096" alt="FullScaleAvg1" src="https://github.com/JJBRosenberg/VR_Optimizations/assets/85509521/a3bd9cae-6d06-40f7-b4b5-880ce5454e7f">
<img width="1095" alt="FullScaleAvg2" src="https://github.com/JJBRosenberg/VR_Optimizations/assets/85509521/074f5efd-46fa-499e-9f09-04f53efb7cd6">
<img width="1091" alt="FullScaleAvg3" src="https://github.com/JJBRosenberg/VR_Optimizations/assets/85509521/f71792e1-c91f-4955-8e73-0eb4a8edab09">


# Analyzing the results.
I used SSIM to compare videos from the control test to other tests. I also used the profiler recording 2000 frames (Unity max) using the CPU and GPU profiler to see what was expensive where.

The 'bad' laptop was unable to run recording software and Unity + VR at the same time so there are unfortunately no reference videos for these 3 tests. 

Because Unity would exit play mode at 2000 frames each recording would have varied lengths even after trimming because it would take different amounts of time to get to 2000 frames. In order to compare them accurately I limited it to the first 20 seconds of play mode.
