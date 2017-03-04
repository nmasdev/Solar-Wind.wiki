# Scenes and Sequences - Your narrative toolkit

## Table of Contents
* [Getting Started](#getting-started)
* [Spikes](#building-your-set)
* [Actors](#casting-call)
* [Sequence File](#telling-a-story)
* [Sequences](#sequence-prefab)

## The Scene
> 'twas a dark and stormy night

**The scene is the general purpose container for narrative actions and dialog.**  
The terminology is going to get confusing, as I unwisely chose 'scene' as the name for this object, but Unity also has a 'scene'. So, to make things a bit clearer, I'll be using _scene_ to refer to the narrative scene, and **scene** to refer to a Unity scene file.

***
### Getting Started
1. Drag a _Scene_ prefab into your **scene** from "Prefabs/Narrative"
2. Double check to make sure the _Scene_ has:  
a) A camera  
b) A canvas

### Building your set
If you want your actors to move about in the scene, we'll need some way of telling where the actors should go to. Enter "spikes".

Spikes are markers which tell actors where to stand. We'll go over how to tell actors to stand at a spike later.  

1. Drag a Spike prefab into your **scene** from "Prefabs/Narrative"  
a) It doesn't *have* to be a child of the _scene_, but it should be  
2. Position your spike where you want the actor to stand. (Keep in mind that the actor will attempt to path to that location, and might not make it exactly there.)
3. Add the spike to the "Spikes" array in the _scene_.  
a) Expand the array length by however many spikes you are adding.  
b) Drag and drop the spike GameObject from the **scene **onto the slot in the inspector.

Once you know where the actors are going to be, position the _scene_ camera to frame up the stage.   
### ***The _Scene_ camera must be disabled when playing the game***  
However, you'll want to enable it for framing.  

**Note: If the camera is a child of another element, make sure you are moving the camera's parent. Since the camera might have animation applied to it, it must be able to move relative to a parent.**

### Casting Call
This is the most complicated part of making a scene. The _scene_ needs to know who will be acting in it, but those actors might not be present in the scene in the editor (i.e. procedural generated NPCs).

There are two ways to get actors into the _scene_

1. Manually add actors from the editor  
a) Expand the "Actors" array in the _scene_ by however many actors you wish to add.  
b) Drag and drop the actor GameObject from the **scene** into the slot on the inspector  
2. Add actors by script  
a) Create a script that will find the actor you want to add to the _scene_ at run-time
b) Use that script to replace/add to the "Actors" array of the _scene_

## Sequences

### Telling a story
**Stories are told through "Sequences".**  
A "Sequence" is a series of stage directions, potentially terminated by a dialog option. Each sequence is defined by a TextAsset.

For example:  
```
/*
--~~======================================~~--
--~~==     DEBUG SCENE - Sequence 2     ==~~--
--~~======================================~~--
*/
speakLine(1, "Fine, fine");
delay(200);
speakLine(0, "Say, do you hear that alarm?");
speakLine(1, "Yea. What do you suppose it's for");
shake(200);
```

### Sequence File Format

The syntax for directions is similar to that of code, so it should be familiar. 
	There is one difference though, you don't need to escape characters in dialog. i.e. use " instead of \"
	Comments are also supported. Both block and single line


***

**Stage Directions**  
Some of these may not yet be implemented. Unimplemented directions will produce a warning at runtime.
***


`moveToSpike( int actor_index, int spike_index, int movement_time )`
- Moves the actor at actor_index to the spike at spike_index over movement_time ms
- NOTE: If I we can get the actors to move like NPCs in the cutscenes then I can remove movement_time

`speakLine( int actor_index, string dialog, int word_time )`
- Makes the actor at actor_index speak dialog. Speaking time will last word_time * number of words in dialog ms
- Each call to speakLine will produce a new speech bubble. If dialog contains multiple lines, they will all be contained in a single bubble

`delay( int delay )`
- Will do nothing for delay milliseconds

`shake( int shake_time )`
- Will shake the screen for shake_time milliseconds

`camToSpike( int spike_index, int movement_time )`
- Moves the scene camera to the spike at spike_index over movement_time ms

`camZoom( float orthographic_scale, int zoom_time )`
- Changes the orthographic_scale of the camera (it's zoom) over zoom_time ms

### Sequence Prefab
Now that you have the story you want to tell, it's time to add that sequence to the _scene_

1. Drag a "Sequence" prefab into your _scene_ from "Prefabs/Narrative"  
a) It doesn't *have* to be a child of the _scene_, but it should be  
2. Give it a descriptive name, you'll be referencing it again in a bit
3. Give it the sequence file to play  
a) Drag your TextAsset containing the stage directions from the asset browser into the "Sequence File" slot in the inspector  

### Branching isn't just for git!
Each sequence can lead to a choice which has multiple outcomes! There is also a default action for each sequence. These choices can lead to new sequences, or call functions on other objects.

To add a dialog choice to the sequence:  

1. Increase the size of the "Dialog Options" array to however many options you want
2. For each choice:  
a) Provide the line of dialog for the choice (required)  
b) Drag the sequence GameObject to transition to into the slot (optional)  
c) Attach any event listeners which should be invoked with this choice (optional)

The default action is the same, but doesn't need a "Choice Text".  
**Note:** If no sequence is provided to any choice or the default action, the _scene_ will end after this sequence.


### Hook up your _scene_
Once you have your sequences, drag the initial sequence GameObject from the scene onto the "Starting Sequence" slot on the _scene_'s inspector.
You can provide additional events for when the scene ends, if these actions should be performed no matter what sequence the scene ends with.

### Starting a scene
Once a scene has been fully set up, all you need to do to start it is call it's `StartScene()` function. This can easily be done by another script in the scene. All you need is a reference to the _scene_ you wish to start.