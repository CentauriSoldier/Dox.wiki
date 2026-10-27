# Dox.Components.DoxBlockTag.Methods.DoxBlockTag

Parent: [Dox.Components.DoxBlockTag.Methods](API-Dox.Components.DoxBlockTag.Methods)

## Description

This is the constructor for the class.

## Parameter(s)

- `table tAliases`: A table of aliases that may be used. Each alias must be unique to every other DoxBlockTag's alias. There must be at least one alias.

- `string sDisplay`: The display text for the tag (as opposed to the alias).

- `boolean|nil bRequired`: Whether this DoxBlockTag is required. Defaults to false if nil.

- `boolean|nil bMultipleAllowed`: Whether multiple of this DoxBlockTag are permitted in a DoxBlock. Defaults to false if nil.

- `boolean|nil bCombined`: Whether the content in each of multiple of this DoxBlockTag should be combined under one section. Defaults to false if nil.

- `boolean|nil bIsUtil`: Whether this DoxBlockTag is a utility tag. If so, it may still be used by the builder but its contents should be ignored in the builder's final output. Defaults to false if nil.

- `number|nil nExtraColumns`: The number of extra columns this DoxBlockTag has. Defaults to 0 if nil. Zero extra columns means one content column; two extra columns means three content columns, as demonstrated by the @param DoxBlockTag.
