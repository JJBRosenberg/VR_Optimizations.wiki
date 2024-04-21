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

# Testing Analysis
Data analysis of data
First test – Full Quality / Lowest Quality
For the first test I used the first test with all settings on highest quality and the test using the lowest quality for everything. These results were output to the 1stTest_FullQuality_LowestQuality.txt file. 

The similarity is of course quite low for what is essentially the same videos averaging 0.6 0.7 overall. Looking at video this the most obvious aspect changing the videos is the fact that the trees spawn in at very different times because of the LOD Trees matched with a low quality preset resulting in very late spawning trees. Despite this I was surprised that the biggest frame to frame drop was only 0.008 between frames 324 and 325. This moment does line up with trees popping into the scene but I still cant explain how there is more variance frame to frame. 

Another interesting note is that the test almost perfectly decreased with almost no increases in similarity over the course of the test.

When looking at frame data in the profiler we can see a dramatic difference  in the CPU range of FPS. The Super low average FPS stays consistently around 150 FPS wth lows of 60 wth the spikes only really last for a single frame. If we look at the high quality video we can see that the FPS hovers around 90  with lows of 20 and extended lows around 50. 
 
Full Quality Settings
 
Lowest Quality settings

Ultimately this doesn’t matter though because the super low test is heavily bottlenecked on the GPU and brings it closer in range to the super high test. This means that for the considerable gain in visual fidelity its worth it as the gains come from the CPU but it will still be bottlenecked by the GPU running the complex VR software and middleware.

My next test is between the fully quality and LOD trees videos to see how much of the difference is just the trees popping in.

Because I didn’t have a high quality preset with LOD trees I compared the medium quality test (everything else being full) with the medium quality test with LOD trees + medium quality.


Second test – LOD / No LOD
This had a very similar results. Disregarding the very edge cases from trimming the SSIM averaged about 0.59 – 0.72. As they are both medium settings tests it makes sense that the peak is slightly higher with a generally higher overall but there is a dip that goes below 0.6 very fractionally. I originally thought this would just be the end of the test and because of trimming but it was near the end but had an increase back over 0.6 again. Looking at the time reference video it was clear that the difference came while waiting for a significant number of trees to spawn but I was still surprised that this test went lower than the absolute worst and best results. 

Interestingly looking at the profiler difference we don’t see many more frame drops in the LOD and non LOD versions it’s more that the LOD versions spikes tend to last for about 3 frames instead of the single frame spikes of the full version.
 
LOD Trees Medium Settings

I want to test the difference between lowest and highest quality settings.

Third Test – High Settings / Low Settings
This test had the highest score starting with 0.74 at the start which helps assist the idea that the trees were a large degree of the difference. However, I was very surprised to see the score drop down under 0.6 twice near the end. Looking at the components of SSIM comparison I can see the luminance is a large part of the equation. 

This test the profiler had quite comparable average FPS on CPU and GPU (around 80) but the high quality version had much lower lows hitting 15 fps and an extended low of around 50 fps at 40% way through the test. The low setting had the same early spike going to about 23 FPS with smaller average dips and no comparable extended low.
 

For the next test I want to see how big the difference between real time and baked lighting

Fourth Test – Real Time / baked lighting
This test is goes from 0.72 to 0.6 which is an average range from what we’ve seen. The jump frame-to-frame is low, representative of the lack of challenge in instantiating the trees. These are shockingly similar results to the change in visual quality so I think this must be a major aspect of what is changed in Unity between quality standards.
The only major surprise for the FPS in this is the unusually high spike on the GPU to 15 FPS near the start whereas in the full quality video it is the CPU spiking at this point. Observing the time video didn’t give an obvious explanation for why the pre-baked scenario would spike here. Each of the averages had an early GPU spike so I can imagine it must be baking the lights on runtime as well after baked in editor time. 
 
Baked lighting


To investigate the lack of difference further next I am going to test between the full quality test and the 100 trees fully quality test. I’m hoping for a decent change in the averages gathered.
Fifth Test – Full Quality / 100 Trees
This test helped me be more confident in my results. It starts at 0.67 and goes down to 0.54. This is definitely a sharp change and helps me affirm that I conducting the tests well. These changes are still much smaller than I initially thought and helped me reassess that even though these visually look quite similar to me at a pixel to pixel level they are still mostly the same videos. 

Another unusually high jump in the GPU and CPU occurs much later than most and doesn’t correspond to any major change being non-LOD tree levels. Ultimately a much smoother less volatile period outside of the this one drop. I wanted to say a background process but it happened in roughly the same position for profilers 1 and 2 and not in 3 which was a more volatile sample overall.
 
100 noLOD trees

For the next test I want to test the Occlusion and no occlusion 100 trees videos to try and find the smallest difference as occlusion shouldn’t affect visible quality.
Sixth Test – Occlusion / Non Occlusion
This was an extremely confusing test. It had very low frame to frame variance which I understood as everything should be similar but the highest was 0.68 and went down to 0.6. Honestly I was expecting a much higher average across the range.






The occlusion LOD had much higher CPU usage but lower GPU usage. I think the calculations of what object should be rendered results in a higher usage of the CPU and overall provides more performance.
 
100LOD Occlusion

Conclusions
Ultimately I think my setup must have interfered with results. I understand that because each frame is compared to the others It will seem closer overall but these repeated range of 0.7-0.6 seemed eerily similar. 
I used scripts in Unity to end at exacty 2000 frames and used editing software to record exactly the first 20 seconds of the video so there is obvious room problems here but in theory I would have assumed this would have made the margin of error larger not smaller.
The test that confused me the most LOD and non LOD trees in test #2 having a relatively small variance of 0.72 to 0.59 considering the popping in of trees at different times greatly affected the content of the screen. 

In terms of performance I think Occlusion is important as it helps spread the load from the GPU to the CPU but it has a surprisingly big hit to visual fidelity. It depends on what the prioritization is for the user.





