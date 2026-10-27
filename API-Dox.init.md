# Dox.init

Parent: [Dox](API-Dox)

## Description

Initializes Dox components, builders and parsers in one require call, after LuaEx. No initializer function or configuration options are returned. Lua caches the module after successful initialization.

## Throws

LUAEX_INIT is not exactly true, class/collection dependencies are absent, or a module fails to load. Failed initialization may leave loaded modules/globals; package.path is restored.

## Example

```lua
require("dox.init");
```
