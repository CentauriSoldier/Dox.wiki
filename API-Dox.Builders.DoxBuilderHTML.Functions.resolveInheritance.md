# Dox.Builders.DoxBuilderHTML.Functions.resolveInheritance

Parent: [Dox.Builders.DoxBuilderHTML.Functions](API-Dox.Builders.DoxBuilderHTML.Functions)

## Description

Resolves an inherited documentation chain, rejects missing targets and cycles, and caches each completed node's content.

## Visibility

local

## Parameter(s)

- `table tTarget`: The finalized documentation node to resolve.

## Return(s)

- `string sContent`: The resolved documentation HTML.
