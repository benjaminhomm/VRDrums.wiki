In this chapter, the technical implementation is explained, including software and hardware components, unity assets, the sequence diagram and the structure of the program with regard to classes and functions.

# Software & Hardware

### Software
* `Unity` for the entire development of the VR application
* `C#` to code the functionalities
* `Blender` for modeling the 3D content (drums, drumsticks)
* `GitHub` as our database in which we manage all content (code and wiki)
* `Google Drive` for further data exchange
* `Adobe PremierePro` for editing the 360 degree background videos and sounds
* `Adobe XD` to design the VRDrums logo and the menu
* `Adobe Illustrator` to create the styleguide
* `Adobe AfterEffects` to animate the loading animation
* `Microsoft Excel` for evaluating the user test results
* `Microsoft Word` for the interview guide and for writing the documentation
* `Microsoft PowerPoint` to create simple graphics and the presentation 
* `Discord` server through which we communicated as a team to discuss the necessary upcoming steps
* `Miro` to distribute tasks using a Kanban Board

### Hardware

* `HTC Vive` VR-Glasses
* `Headphones` are integrated in the VR-Glasses

# Unity Assets
The Unity Assets described below can be accessed in the [Drive folder](https://drive.google.com/drive/folders/1qBm4bZMpoXIKeV1uqRYFm8Rtcomck5lQ?usp=sharing).

## 3D Modelling in Blender

First we thought about downloading free 3D models, but we quickly decided against it, and designed the drums for our VR application on our own in Blender. Initially we had some troubles, because Blender is not the easiest program for beginners, but with a some time and patience, we mastered that too and learned a lot from it. We have modeled three different drums: a traditional djembe for the nature scene, a kettledrum for the concert scene and a futuristic drumpad for the space scene. The fbx-files are uploaded in the [Drive folder](https://drive.google.com/drive/folders/1qBm4bZMpoXIKeV1uqRYFm8Rtcomck5lQ?usp=sharing).

![blender grid](https://user-images.githubusercontent.com/73597911/106301882-8bfa1a80-6258-11eb-97e4-5d0264d76754.png)

## Background Material and Drum Sounds
### 360 Degree Videos and Background Sounds
To make the experience more immersive, we used 360 degree VR videos instead of static images for our surroundings.
After an extensive search for suitable materials, we decided to use videos from [storyblocks.com](https://www.storyblocks.com/). The videos were slowed down to prevent motion sickness and edited so that a seamless transition for an endless loop is possible, before we integrated them in Unity. 

To make it even more realistic, we additionally included suitable background sounds for each of our scenes. By clicking on the pictures below, the videos (including sounds) can be played.

[![menu](https://user-images.githubusercontent.com/73597911/106301888-8d2b4780-6258-11eb-9c05-68340d838990.png)](https://drive.google.com/file/d/12trNvNw8FhjqYZe0ORKTYjvS4Z0mULGG/view?usp=sharing)
These abstract shapes in the CI colors of VRDrums serve as the surrounding for the main menu. A motivating rhythm runs as music.

[![space](https://user-images.githubusercontent.com/73597911/106301896-8e5c7480-6258-11eb-9923-040263bd843a.png)](https://drive.google.com/file/d/1KtqXi08oTMzSZ7sgc3i96f-j4jq3aTne/view?usp=sharing)
The space scene is visualized using this blue, mystical star scens, including matching space sounds. 

[![concert](https://user-images.githubusercontent.com/73597911/106301886-8c92b100-6258-11eb-98a3-f124ede619cf.png)](https://drive.google.com/file/d/1EGNgbn_b2IBWok0_MiXXH7FY5sqj4X2I/view?usp=sharing)
In the concert scene, the stage of the Elbphilharmonie in Hamburg is uesd. Subtle, very soft sounds can be heard.

[![nature](https://user-images.githubusercontent.com/73597911/106301892-8dc3de00-6258-11eb-9260-b333c96d805f.png)](https://drive.google.com/file/d/1xZhIMADKKQ7L4uXYPb-NQaTP-wP0oWEq/view?usp=sharing)
We have selected an idyllic forest scenery for the nature scene with quiet rush of water and the chirping of birds sounds.


### Drum Sounds
When looking for suitable drum sounds, a few aspects had to be considered. In addition to a good sound quality, we made sure that the samples have approximately the same length and volume in order to achieve a coherent overall concept. The drum beats differ depending on the scene, but of course they should go well together within the scenes. We found what we were looking for at [sampleswap.org](https://sampleswap.org/index.php). The different drum sounds for the individual scenes can be found in the [Drive folder](https://drive.google.com/drive/folders/1qBm4bZMpoXIKeV1uqRYFm8Rtcomck5lQ?usp=sharing).

## Menu Concept
Before we decided on a variant for the structure of the menu, we outlined a few possibilities. These were then discussed in the team and a joint decision was made.
![Scribbles_Menu](https://user-images.githubusercontent.com/73597911/106318702-958f7c80-6270-11eb-985e-bf38d4f63a74.jpg)

The final menu can be seen in the following picture.

![menu screenshot](https://user-images.githubusercontent.com/73597911/106361865-0b9eec80-6320-11eb-81d1-684b68b98f68.png)

So as not to disturb the user flow, we additionally animated our own loading animation, which is shown as transition from the menu to the respective scene. 

<img width="300" alt="Loading Animation" src="https://user-images.githubusercontent.com/73597911/104169342-b39b5700-53ff-11eb-9593-8c7e4ad004e5.gif">


# Unity Implementation 

## Scenes

### Welcoming and Menu
The `Start Scene` is the menu in which the player can start the game and select a desired scene.

#### Components
* `Plane` which represents our VRDrums logo
* `Player` predefined SteamVR player
* `Teleporting & TeleportPoint` to give the player the possibility to teleport to the center of the scene
* `VideoPlayer` contains the 360 degree video (and Target Texture), which is played using a Skybox
* `Canvas` GameObject which contains the different phases of the menu

The **Canvas GameObject** has three different GameObjects as child elements. The GameObject `StartMenu` is by default active and contains the logo and a `Start Game` button. By clicking on the button, `StartMenu` is deactivated and `ChooseSceneMenu` is displayed. This new GameObject includes another three action options where the user can choose the scene. After the selection, a `loading animation` is displayed and the selected scene is loaded.

### Space, Nature & Concert
The scenarios are represented within three different Unity scenes.

#### Components
* `Plane` which represents the ground of the different scenes 
* `Drums` contains the drums which we created in Blender
* `Player` predefined SteamVR player
* `Teleporting & TeleportPoint` to give the player the possibility to teleport to the center of the scene
* `VideoPlayer` contains the 360 degree video (and Target Texture), which is played using a Skybox 
* `Post-Processing Profile` (Post-Process Volume & Post-Process Layer) was used to create a glowing effect in the space scene

***

## Drums

While we've created the drums in Blender, we made sure that the playable area is separated from the rest. So we were able to ensure in Unity that only that area plays the sound when hit. To be able to play the sound, we put a `MeshCollider` on this surface. As soon as the hands of the `SteamVR player` collide with the surface, a function is called in the script (more details on the function follow below). The area has an `Audio Source`, which contains the AudioClip. This is played by the function in the script. 3D sound settings were used to make it more realistic. The area also has a ParticleSystem as a child element. This is called when there is a collision and is therefore played by the function.

All settings differ in the scenes in order to adapt them to the atmosphere and to enable a realistic scene.


## Particle System

* `Water Splash` in the Nature Scene
* `Glowing and flying elements` in the Space Scene
* `Ascending pulse rings` in the Concert Scene

## Sounds

* `Tabla/Conga sounds` in the Nature Scene
* `Laser-like sounds` in the Space Scene
* `Snare/Tom sounds` in the Concert Scene

***

##  Sequence Diagram

### ChooseScene.cs + Unity settings

<img width="620" alt="chooseScene" src="https://user-images.githubusercontent.com/73597911/106356836-d59f3f80-6302-11eb-84ed-6cef3111ba37.png">

***

### GenerateSound.cs
<img width="620" alt="generateSound" src="https://user-images.githubusercontent.com/73597911/106356837-d637d600-6302-11eb-92fb-db59ca811627.png">

## Interaction and Summarized Functionality

At the beginning of the game, the player is in the **Start Scene**. Here he sees the logo and the **Start Game button**. As soon as the button is clicked, the currently shown **GameObject** `StartMenu` is hidden and a new **GameObject** `ChooseSceneMenu` is displayed, which is the menu for selecting the scene. This consists of further buttons and images that represent the respective scene. As soon as one of the given buttons has been selected, the associated scene is loaded. This is done using the `ChooseScene.cs` script. For this purpose, the scenes were specified in the `Build Settings` of the project. These receive a unique ID, which can be used to load the scene in the script using the `SceneManager.LoadScene(number of scene)` function. When the buttons are selected, a sound is also played as feedback.

<img width="620" alt="buildSettings" src="https://user-images.githubusercontent.com/73250819/103752766-6b002a00-500a-11eb-8d84-ffb824d0251c.png">

As soon as the new scene has been loaded, the user is in the new scene. The `teleport` function helps the user to be placed exactly in front of the drums. The drums consist of different elements and only the playable element has a **MeshCollider**. As soon as the virtual hands of the player hit them, the `onCollisionEnter(Collision collision)` function is called in the `GenerateSound.cs` class. This plays an **audio source** `drumBeat.PlayOneShot(drumBeat.clip);` which has been specified in advance for the specific drum. In addition, a **particle system** was attached to the drum element. This serves as an additional fun factor and should also provide visual feedback. The particle system is triggered in the same function `Particle.GetComponent<ParticleSystem>().Play();`. As soon as the user hits the drum element, the sound and the particle system are played once. In order to receive additional haptic feedback, the **vibration** of the controller is triggered `.TriggerHapticPulse(3500);`.

The different scenes `nature`, `space` and `concert` have certain properties and thus differ in the type of drums, the sound, different particle systems and the respective environment. **360 degree videos** were used to create a realistic environment. These were loaded into a `skybox`. In addition, the drums are **illuminated** differently through settings in the project and thus scene-related effects are displayed. The particle systems also differ in the scenes. While **water splashes** can be seen in nature, **glowing particles** are shown in the space and **ascending pulse rings** in the concert scene when hitting the drum. The sounds for this are also chosen appropriately and respresents the scene.

## Adjustments to play drums without VR Glasses
Because of the corona-lockdown, we were not longer able to go to the VR laboratory and finish developing our application. As a result, we wouldn't also be able to demonstrate our project, as the interaction is not possible without the hands (VR controllers). We therefore decided to adapt the application for demonstration purposes and to enable the interaction on a computer using the mouse and the keyboard. For this, minor adjustments were made in the settings and a new script was written. The script has the function `onMouseOver()` and responses to `Input.GetMouseButtonDown(0)`. To get the mouse position, the `Ray` and `RayCastHit` were used. This enabled the sound and the particle system to be triggered by a mouse click on the playable surface.