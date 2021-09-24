Note, this is a synopsis of Unity's [MLAPI Documentation](https://docs-multiplayer.unity3d.com/).

## Change what your class inherits

To make a component network capable, in needs to inherit from '[NetworkBehaviour](https://docs-multiplayer.unity3d.com/docs/mlapi-basics/networkbehavior)' instead of 'MonoBehaviour'. Any classes that inherit a class extending NetworkBehaviour (Such as BaseActor) will also be networked.

## Add a NetworkObject component

Your class must have a [NetworkObject](https://docs-multiplayer.unity3d.com/docs/mlapi-basics/networkobject) component on the same element in the hierarchy as your component that uses NetworkBehaviour, usually the topmost element in the hierarchy. [NetworkTransform](https://docs-multiplayer.unity3d.com/docs/components/networktransform) and [NetworkAnimator](https://docs-multiplayer.unity3d.com/docs/components/networkanimator) are also available which sync transforms and animators automatically, although be aware that NetworkTransform does NOT sync scale, and NetworkAnimator does NOT sync trigger parameters.

## Add your prefab to the NetworkManager

There is a NetworkManager prefab in the 'Prefabs' root folder. You will now need to add a prefab for your object to the list it provides so that the server knows how to spawn your prefab.

## Spawn your prefab when desired

TODO - See [this guide](https://docs-multiplayer.unity3d.com/docs/mlapi-basics/object-spawning) for info. You need to 'spawn' the object on the server only, meaning you need to use a [ServerRPC](https://docs-multiplayer.unity3d.com/docs/advanced-topics/message-system/serverrpc) call on whatever object is spawning your prefab to tell the server to actually spawn it.