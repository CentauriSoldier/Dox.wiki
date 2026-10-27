# Dox

# Dox

Dox turns structured source comments into browsable HTML documentation and
Pulsar autocomplete packages. Keep names, descriptions, parameters, return
values and examples beside the code they describe.

### Initialize and generate

```lua
local initLuaEx = require("LuaEx.load");
initLuaEx();
require("dox.init");

local document = DoxLua("My project");
document.setOutputPath("docs");
document.importFiles({"MyLibrary.lua"});
document.refresh();
document.export("index");
```

Place the LuaEx and dox folders on the module search path, and create the output
directory before exporting. Dox initializes immediately on import and requires
` LUAEX_INIT == true `.

Select ` Dox.BUILDER.PULSAR_LUA ` with ` document.setBuilder ` to export a Pulsar
package ZIP from the same comments. The [Dox API](API-Dox) covers parsers, tags,
builders, page palettes, syntax-highlighting themes and output settings.

## API

- [Dox](API-Dox)
