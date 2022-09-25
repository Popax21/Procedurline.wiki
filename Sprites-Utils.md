## `SpriteAnimationDataProcessor`
An `IAsyncDataProcessor<Sprite, string, Sprite.Animation>` which wraps an `IAsyncDataProcessor<Sprite, string, SpriteAnimationData>` by getting an animation's original data, and creating a new animation in a texture scope determined using a callback using the processed data. This can be used if one wishes to process frames as [`TextureData`](Texture-Handling#TextureData) instances instead of `MTexture`s.

## `SpriteColorMatrixProcessor`
An `IDataProcessor<Sprite, string, SpriteAnimationData>` which applies a [color matrix](Utils) to all pixels contained in the animation data. Can be used in combination with recolor matrices (which can be calculated using [`ColorUtils`](Utils#ColorUtils)) to easily recolor a sprite.

## `SpriteOverlayProcessor`
An `IAsyncDataProcessor<Sprite, string, SpriteAnimationData>` which either overlays a single texture, or another animation over all frames of the animation.

## `SpriteMultiplexer`
An `IDataProcessor<Sprite, string, Sprite.Animation>` which uses a [`DataScopeMultiplexer<Sprite>`](Data-Utils#datascopemultiplexert) to select which sprite's animations should be utilized. Can be used to switch between different sprites at runtime.

## `SpriteUtils`
Contains various miscellaneous helper methods which can be used to access and modify sprites.