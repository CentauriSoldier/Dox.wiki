# Dox.Methods.setBlockTagOrder

Parent: [Dox.Methods](API-Dox.Methods)

## Description

Sets this instance's documentation section order using tag aliases. Unlisted tags retain their existing relative order after listed tags. Repeated items within a section retain source order. Call refresh before exporting the new order.

## Parameter(s)

- `table|nil tAliases`: A contiguous alias list; nil or an empty list restores the original order. Aliases are case-insensitive. Unknown aliases and aliases identifying the same tag more than once are rejected before the order changes.
