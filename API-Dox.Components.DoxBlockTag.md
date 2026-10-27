# Dox.Components.DoxBlockTag

Parent: [Dox.Components](API-Dox.Components)

## Description

Used to create DoxBlockTags used in a Dox parser.
While Dox ships with many pre-made DoxBlockTags, users may also create and add their own by subclassing Dox.

## Example

```lua
    local tAliases          = {"fqxn"};
    local sDisplay          = "FQXN";
    local bRequired         = true;
    local bMultipleAllowed  = false;
    local bCombined         = false;
    local bUtil             = false;
    local nExtraColumns     = 0;
    local oFQXN             = DoxBlockTag(tAliases, sDisplay, bRequired, bMultipleAllowed, bCombined, bUtil, nExtraColumns);
    --TODO more examples
```

## Members

- [Dox.Components.DoxBlockTag.Methods](API-Dox.Components.DoxBlockTag.Methods)
