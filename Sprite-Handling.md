Procedural modification of sprites is one of the primary goals Procedurline was designed for. As such, it provides a lot of different flexible ways sprite processing can be performed. Fundamentally, there are two distinct kinds of sprite processing:
- *static* processing: processing with the end goal of creating a new, separate `Sprite` instance which can then be used instead of loading them from disk. This method of processing is used for e.g. custom game element sprites.
- *dynamic* processing: processing which targets already existing sprites with the goal of modifying what is shown on screen. They don't create new `Sprite` instances, and one can target every sprite in the game. This method of processing is used for e.g. skinmods.

Static sprite processing takes the form of [custom sprites](Custom-Sprites), while dynamic processing is achieved using the global sprite animation mixer (`DynamicAnimationMixer`) and animation processor (`DynamicAnimationProcessor`) contained in the `SpriteManager` (accessed using `ProcedurlineModule.SpriteManager`).

## Sprite IDs
**TODO**

## `SpriteAnimationData`
`SpriteAnimationData` is to `Sprite.Animation` what [`TextureData`](Texture-Handling#texturedata) is to actual textures. Instances of it contain an array of `TextureData` instances as frames, in addition to animation metadata. The sprite manager contains methods to convert a `SpriteAnimationData` instance to and from a `Sprite.Animation`.

This class is usually used for [data processors](Data-Processing) which modify sprite animations. However, sometimes, one doesn't wish to create a completely new animation, which comes with additional resource usage as completely new textures have to be created. In these cases, the processors instead use `Sprite.Animation` as their data class. These processors are referred to as "mixers", and they should swap out the animation reference with another `Sprite.Animation` instance (or `null` to signify "no animation") to effectively "mix in" another animation into the sprite.

## `SpriteHandler`
To implement its sprite processing stack, Procedurline needs to keep track of some data per sprite. This is done using a `SpriteHandler` instance, which is attached to every active sprite in the scene. These sprite handlers keep track of the current status of animation processing, cache a processor task for every animation, so the actual processor don't get invoked every time, and handle sprite animation invalidation.

Procedurline automatically attaches a sprite handler to all sprites in the scene. Sometimes though, Procedurline doesn't notice a sprite, because e.g. another entity/component is proxying for it. In this case, `SpriteManager.CreateSpriteHandler` can be used to still assign a handler to this sprite. You are then responsible for disposing it once the sprite isn't used anymore yourself.

## Dynamic Processing Pipeline
The entry point to dynamic animation processing is the `DynamicAnimationMixer`, which is [`CompositeAsyncDataProcessor<Sprite, string, Sprite.Animation>`](Data-Utils#compositeasyncdataprocessort-i-d). Every animation displayed by a sprite with an attached `SpriteHandler` first gets passed through this animation mixer. As such, you can modify all sprite animations in the game from here. Procedurline automatically registers default scopes (including `$DYNAMIC`) on all keys passing through this mixer.

Procedurline also invokes the `DynamicAnimationProcessor` at `order=0`, by registering a wrapped [`SpriteAnimationDataProcessor`](Sprite-Utils#spriteanimationdataprocessor). It obtains the current animation's `SpriteAnimationData`, passes it through the processor, and then, if the data was modified, creates a new animation using the modified data, which is then used for all further animation mixers. This created sprite animation is separately cached in a special [`SpriteAnimationCache`](Sprite-Utils#spriteanimationcache), whose texture scope is `/GLOBAL/DYNANIMCACHE`, and is accessible using the `DynamicAnimationCache` field.


**TODO**