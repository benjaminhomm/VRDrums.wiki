The idea-finding process with its several iterations and the project scope are described in this chapter.

The underlying idea right from the start was to develop a VR application where it is possible to play drums in VR. A great advantage of this basic idea is, that the user does not have to own a drum kit. That goes along with the volume that such drums produce, which would disturb the neighbours. These problems can be solved by VRDrums. 

# Initial Idea
Our first concrete idea was, to develop a tutorial-like drum game for a traditional drum set. For this, the user has the choice between different levels: beginner, advanced and professional. Each level provides several (well-known) songs, which can be played as some kind of tutorial. Indication-lights flying towards the drumer indicate the drum to be played next. A visual feedback shows whether the drum hit was performed at the right time or not. 


# Refined Idea
After a short time, we decided to refine our idea. We moved away from playing a real drum set and focussed more on a playful aspect and the possibility of trying out different things. The user can choose and place different percussion instruments in a room and create an own composition of drums and sounds. The two controllers serve as drum sticks and the drum beats are supported by visual feedback. 


# Final Idea / Project Scope
After several weeks working on the project, individual aspects were picked out of both previous ideas again and were combined with some new aspects into the final idea - we stayed with this concept until the end of the project.

The final idea was to give the user the opportunity to choose from different scenes in a menu. These scenes have predefined sets of drums that produce different sounds and visual effects. The feedback of a drum beat should take place on a multimodal level. Therefore, in addition to the sounds (acoustic) and the visual effects, we decided to implement additional haptical feedback (vibration) on the controller. The environment has to be designed as realistic and immersive as possible. Not only the drumming, but also the atmosphere should be an experience for the user now. 

## Project Scope: To develop a VR application that works as follows...
* VRDrums is opened
* The user can choose from three scenes in an interactive VR menu: Space, Nature and Concert (Elbphilharmonie)
* The scene is loaded by a transition from the menu to the scene in which an own created loading animation is shown
* In the scene the user sees a moving 360 degree background video
* In addition, suitable background noises can be heard, which make the experience even more realistic
* There are four (color-coded) drums in front of the user, which differ depending on the scene
* When the drums are hit, different drum sounds can be heard, that vary depending on the scene (soundset) and are also different per drum within the scene
* In addition, a visual feedback can be seen after a successful beat, which is implemented in the form of a particle system
* Each hit also triggers haptic feedback on the controller
