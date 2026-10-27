# Dox.Functions.extractLuaComments

Parent: [Dox.Functions](API-Dox.Functions)

## Description

Collects actual Lua Dox comments, skipping quoted strings, long strings, ordinary comments, and incomplete blocks. Escaped example brackets remain unchanged for the existing MIME preprocessor.

## Visibility

local

## Parameter(s)

- `string sInput`: Lua source text.

## Return(s)

- `string Complete`: Dox comments joined with newlines.
