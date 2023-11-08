# Welcome my home page!
## Maya
### Rule of thirds and fives tool
This is an overlay for any camera in maya but is coded to fit a cinematic camera. It will create a rule a thirds rig and hide it if pressed again, then if you remove the rule of thirds and press the fives tool it will create an overlay of the fives grid over the camera, the focal length and aspet ration will not affect the grids and can adapt.

https://github.com/erin-mcm/ALA_Scripts_TD/assets/118886768/a6207d7f-a869-4740-a179-ace26c7c8e05

### Modelling stage
This tool creates a working modelling stage and turntable render of models. This creates a simple and effective way for modeleers to have something to present in daileis as well as cutting their time down just for reviews.

### Rig template
This tool was created and works only with shotgrid, once you open a file from shotgrid it brings in the model or associated asset and sets up the intiial part of the rig - this cuts down time significantly as artists will have to set up ultiple rigs in the same way and the intial part is just manual labour or initiating it.

## Katana 
### Light group pull
This tool pulls light group names going up stream from any rigs name "lg_name" this name is then placed un the lights that are children of that rig and then when the button of the light group names are pulled the array is filled out with the LPE checkbox being ticked. There is a function that ignores muted and overridden muted light group names. This was inspired by ILMs Katana tools.

https://github.com/erin-mcm/ALA_Scripts_TD/assets/118886768/cea1ab58-2413-4045-9ef9-e8fa71b82059

## Nuke
### Preferences and wiggle nodes
I recently dabbled in nuke coding and helping composition artists, some of the work I did was shorctus to opening nodes and allowing for artists o continuously add opened nodes onto their preferences tab as well as shaking nodes or wiggling them to break them. 

## Blender
### Animation Playblast
While working on coffee brake I had realised that animators did not have a playblast and this could cause major time issues therefore I had created this script that could ignore text, grease pencil, autoplay and stamp date and time with any specified frame ranges that the artists would like, all optional. The video demo of this can be found under animaiton playblast mp4 in my repository.

https://github.com/erin-mcm/ALA_Scripts_TD/assets/118886768/6172b03c-db2a-47cd-b1d0-f184d2bb0892

### Turntable
Another issue that was raised was having a catered model turntable to see their asset in detial and rendered in Eevee (this can be changed to cycles easily but we rendered the short film in eevee). This can help modelers significantly in time and for reviews. In the code you will notice that the script spawns in a sphere and then deletes the sphere. This sphere is created to the size of the model so that the camera will centre to perfectly fit the model inframe instead of having cutt off edges when it turns. I had to adapt to this as the camera would only centre on an object front on which can cause issues if it is longer than that cross-section.

https://github.com/erin-mcm/ALA_Scripts_TD/assets/118886768/24cc0a9d-83c8-49ff-9265-81a154d846f0

## Link to coffee break: https://youtu.be/T57aCLYdX9M?feature=shared 
