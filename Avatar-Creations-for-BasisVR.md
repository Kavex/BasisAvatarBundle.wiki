# Easy A to Z Uploading an Avatar

This tutorial is meant to get a basic avatar into BasisVR. You must already have some skill with unity. 

1. Install [Unity Hub](https://unity.com/download) 

2. Install [Unity 6 6000.0.29f1](https://unity.com/releases/editor/archive): unityhub://6000.0.29f1/9fafe5c9db65

3. When installing make sure you also install the **Windows Build Support (IL2CPP)** module. If you miss adding the module you can always go back to **Installs** in the unity hub and click on the gear icon and add the module

![image](https://github.com/user-attachments/assets/15ad301d-946c-4638-9758-4d0243ca1698)

4. Download Copy of [BasisVR](https://github.com/BasisVR/Basis/archive/refs/heads/main.zip)

5. Extract the main.zip

6. In Unity Hub, Added a project from disk 

![image](https://github.com/user-attachments/assets/36178fc2-8393-4fb0-a228-786b2e02c4ea)

7. Add the project from Basis-main\Basis

![image](https://github.com/user-attachments/assets/76832ff0-7afc-49b6-a1e0-b5bad1f306b2)

8. Open the project (make sure you open in the right version of unity if you have more than one version installed)

9. Open a basic scene

![image](https://github.com/user-attachments/assets/b006b860-cd15-4495-a03d-1100dc126c2a)

10. Add your avatar to unity and make sure the model rig is set to humanoid. Check the [BasisVR Wiki](https://github.com/BasisVR/Basis/wiki/Avatars#import-model) if you need more info on this. 

![image](https://github.com/user-attachments/assets/95bf7a7b-cf73-456a-b5bd-5987608ca5a4)


11. Add the FXB to your scene

![image](https://github.com/user-attachments/assets/c2be6bc2-b293-4776-b6ff-356f04afd417)

12. Make sure your avatar has a Animator on it and if not make one. 

![image](https://github.com/user-attachments/assets/2818650d-fb4a-4788-b50f-d262c827c18c)

13. Add new component to the root of the avatar: **Basis Avatar**

![image](https://github.com/user-attachments/assets/2cdae041-207a-4a99-81c0-7ff5fee7201d)

14. (Must Do) Add a name and description (make it simple if you want but must have data in them)

![image](https://github.com/user-attachments/assets/3253213a-4b11-4260-9af9-866d518e10d2)

15. Make sure to set the skin mesh for your model for face viseme and face blink 

![image](https://github.com/user-attachments/assets/c607421a-15e2-4945-927f-9946b4e909e4)

16. Turn on Eye and Mouth Gizmo and move them to where it should be 

![image](https://github.com/user-attachments/assets/9f9732b2-c331-455f-9828-5a06ac842374)

17. Set your visemes. if you are using a VRChat avatar it should looks like this. If you do not have visemes then your mouth will not move. 

![image](https://github.com/user-attachments/assets/6de8dbac-9d38-498a-b69e-032c244fdc1c)

18. Add your blink blendshape. Much like the visemes, you may already have a blink built in. if not then you will not blink. 

![image](https://github.com/user-attachments/assets/1858dd7a-e2f1-4119-aa1a-d20b60854192)

19. We will not be added jiggle physics, please refer to the [basis wiki](https://github.com/BasisVR/Basis/wiki/Avatars#jiggles-optional) for that info.  

20. You should be able to us any URP Shader you want. Here is a free [toon shader](https://assetstore.unity.com/packages/vfx/shaders/urp-simple-toon-shader-243515). 

21. Click Avatar Bundle

![image](https://github.com/user-attachments/assets/ca53b33e-367a-408c-a804-43392d4026a1)

22. Upload the .BasisEncyptedBundle and .BasisEncyptedMeta to direct linking host. Read [Basis Wiki](https://github.com/BasisVR/Basis/wiki/Avatars#uploading-your-avatar) for using Google Drive.

![image](https://github.com/user-attachments/assets/65f5e3a1-5b13-464c-8a4d-795d3fe1caea)

23. Save the do not upload password otherwise you will not be able to decode the avatar

24. In Basis when you open avatar you can paste in the links for the .BasisEncyptedBundle and .BasisEncyptedMeta then paste in the long password from dontuploadmepassword.txt



 