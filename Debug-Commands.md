Procedurline implements a few debug commands which can be used to observe and debug some of its internal state:

## `pl_invlscope [scope]`
Invalidates the given default data scope. Valid scopes are: `$GLOBAL` (default), `$SCENE`, `$LEVEL`, `$SPRITE`, `$PLAYER`, `$DYNAMIC`

See: [Data Scoping](Data-Scoping)

## `pl_texscopes`
Lists all texture scopes

See: [Texture Ownership](Texture-Ownership)

## `pl_dumptexs [path]`
Lists all textures which are in the texture scope with given path. Default: `/GLOBAL/`

See: [Texture Ownership](Texture-Ownership)

## `pl_texcache`
Displays information about the texture cache's current state.

See: [Texture Cache](Texture-Cache)

## `pl_evicttex`
Evicts all textures currently in the texture cache.

See: [Texture Cache](Texture-Cache)
