# Dox

## Description

**Dox** auto-generates documentation for code by reading and parsing comment blocks.

Note: Dox is intended only to be used by being subclassed.

Subclasses of Dox (called parsers), provide the required parameters to properly parse comments blocks for specific languages.

[![](https://i.imgflip.com/910ysh.jpg)](https://imgflip.com/i/910ysh)

--...Meta End

## Bug(s)

In an FQXN with multiple spaces, only the first is handled correcly.

## TODO

- allow user to suround content block with (optional tags) tags...

- color dead anchor links

- add option to get and print TODO, BUG, etc.

- parse single-line comments too

- add tooltip with @des info (if available) in sidemenu items

- allow custom BlockTag sort order (in what order items are displayed in the output)

- allow escaping . in FQXN

- fix bug in fqxns with multiple-spaces

## Summary

Below is the layout and hierarchy of Dox and all its elements.

## 📦 Parsers

Language-specific modules that scan your source for ` --[[! … ]] ` blocks and ` @tags `, then emit **DoxBlockTag** objects.

- ` DoxSyntax.lua ` – core tokenizer, finds raw tags and text

- ` DoxLua.lua `, ` DoxCPP.lua `, etc. – apply comment-style rules and normalize into ` DoxBlockTag `

## 🔧 Components

Core in-memory models and the abstract builder interface.

- **DoxBlockTag.lua** – represents one ` @tag ` (name, type, description)

- **DoxBlock.lua** – groups tags & text into a logical block

- **DoxBuilder.lua** – abstract base with ` refresh() ` and ` build() ` signatures

- **DoxMime.lua** – escaping & formatting helpers

## 🏗️ Builders

##### HTML Builder

- ` DoxBuilderHTML.lua ` – nests by FQXN, injects CSS/JS, outputs HTML page

- ` Data/dox.css ` & ` prism.js ` for styling & highlighting

##### PulsarLua Builder

- ` DoxBuilderPulsarLua.lua ` – filters ` @display PulsarLua `, builds nested table, emits JSON (to adapt for CSON snippets)

## 🔄 How It Fits Together

1. **Parse** source → ` DoxBlockTag ` → ` DoxBlock `

2. **Refresh** in builder → nest by FQXN → ` tFinalizedData `

3. **Build** in builder → serialize to HTML/JSON/CSON

4. **Output** injected into docs or editor snippets

## Field(s) - Private

- `string blockOpen`: Set during contruction, this is the string that tells Dox when to **start** reading a [DoxBlock](#Dox.Components.DoxBlock).

- `string blockClose`: Set during contruction, this is the string that tells Dox when to **stop** reading a [DoxBlock](#Dox.Components.DoxBlock).

- `table blockTags`: A complete list of [DoxBlockTags](API-Dox.Components.DoxBlockTag) available to the instance.

It's built during construction by first importing all built-in [DoxBlockTags](API-Dox.Components.DoxBlockTag), then by creating and inserting the example **BlockTags** and finally by inputting all input varargs (input **BlockTags**) if any are provided.--TODO FINISH

## Example

```lua
    --[[!
        @fqxn Dox
        @desc <strong>Dox</strong> auto-generates documentation for code by reading and parsing comment blocks.
        <br><br>
        <br><br>Note:Dox is intended only to be used by being subclassed.
        <br><br>Subclasses of Dox (called parsers), provide the required parameters to properly parse comments blocks for specific languages.
        @ex<br>--Many Wow! How Yay! Much Meta!
        <br><br>--...Meta End
    !]]
```

## Example

```lua
--for this example, we're using Lua

--create the Lua language parser object (with the project name)
local oDoxLua = DoxLua("MyProject");

--import a directory recursively (read & parse files)
local pImport = "C:\\Path\\To\\My\\Project"

local function importFiles(pDir)

    for _, pFile in pairs(io.listfiles(pDir, false, nil, "lua")) do
        oDoxLua.importFile(pFile, true); --don't refresh the data until we're done importing
        --print(pFile);
    end

end

local tFolders = io.listdirs(pImport, true, importFiles); --set recursion to true

--set the output path
oDoxLua.setOutputPath("C:\\Users\\MyUsername\\MyProject");

--[[we don't need to set a Dox.BUILDER since it defaults
    to Dox.BUILDER.HTML and that's what we want]]

--refresh the data
oDoxLua.refresh();

--export html help file.
oDoxLua.export(); --profit!
```

## Members

- [Dox.Builders](API-Dox.Builders)

- [Dox.Components](API-Dox.Components)

- [Dox.Fields](API-Dox.Fields)

- [Dox.Functions](API-Dox.Functions)

- [Dox.Glossary](API-Dox.Glossary)

- [Dox.Methods](API-Dox.Methods)

- [Dox.PRISM](API-Dox.PRISM)

- [Dox.Statics](API-Dox.Statics)

- [Dox.THEME](API-Dox.THEME)

- [Dox.init](API-Dox.init)
