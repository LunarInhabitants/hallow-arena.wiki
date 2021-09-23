Creating a new character is a complex, multi step process.

## Create a character-specific component

Inside '_Code/Player', create a folder for your character, then create a class in there. Character classes usually follow the name '{Character Name}Actor'. Make sure this class inherits from 'BaseActor' or a subclass of it. The rest can be built later.

## Get a model

A character needs a model to be built off of. Find or create one, and make sure it's rigged. This file (And everything relating to that character) should be placed in 'Prefabs/Characters/{Character Name}'. When editing the model file, first go to the 'Rig' tab. Set the 'Animation Type' to 'Humanoid' and make sure 'Avatar Definition' is set to 'Create From This Model'. If you have any animations, you need to ensure that their Rig settings are the same, except 'Avatar Definition' should be set to 'Copy From Other Avatar', from which you select the avatar from the model. The avatar object is held within the model object, but the asset browser accessed from the inspector should let you find it easily.

## Create a Prefab Variant of the model

Now, right click the model and go to 'Create/Prefab Variant'. The newly created asset is now what you'll be editing from hereon out. Since it's a prefab variant, we can add stuff to it, and should the model change, the prefab will update automatically.

## Add the necessary components

Open up the prefab variant you made earlier. The prefab variant needs these necessary components on the top-most element in the hierarchy. Ideally, most of these should be created automatically when your character component is added, but here's a checklist just to make sure.

* Animator - This should already be here if you set the rig settings correctly.
* Character Controller - This is both a collider and a basic physics handler that can handle character animations, steps and such forth.
* NetworkObject - Makes this object available for networking.
* NetworkTransform - Handles networking of character transforms.
* NetworkAnimator - Handles networking of the Animator component.
* {Your Character Component} - The actual character-specific logic.

## Add an actor definition

Preferable next to your prefab variant, right click and go to 'Create/Hallow Arena/Actors/Actor Definition'. This specifies metadata related to your actor for use in UIs and such.

* Internal ID - Must be a unique ID, but can be anything you want. Used by the server to spawn the correct actor (You cannot pass Unity Objects across the network boundary).
* Display Name - The name of the character as shown in the UI.
* Icon - The icon shown in the UI.
* Prefab - Point to your prefab variant.

## Add definition to the Game Database

To actually make the character available for spawning, its definition needs to be added to the [[Game Database]]. Select the GameDatabase object within the root 'Prefabs' directory and add your new actor definition to the relevant list. Your actor is now spawnable.

## Build your character

Your character will likely need animations and logic, but that's up to you. Check out the existing characters for an idea of what to do. Not that animation graphs have a predefined initial set of parameters you can use to quickly set up blend trees for running, strafing and attacking.