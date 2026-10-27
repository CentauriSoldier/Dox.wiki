# Dox.Functions.escapePattern

Parent: [Dox.Functions](API-Dox.Functions)

## Description

Escapes special characters in a string so it can be used in a Lua pattern match.

Used by the [extractBlockStrings](#Classes.Dox.Methods.extractBlockStrings) method.

## Visibility

local

## Parameter(s)

- `string pattern`: A string containing the pattern to be escaped.

## Return(s)

- `Returns the`: escaped string with special characters prefixed by a `%`.
