# Dox.Builders.DoxBuilderHTML.Methods.getExampleWrapper

Parent: [Dox.Builders.DoxBuilderHTML.Methods](API-Dox.Builders.DoxBuilderHTML.Methods)

## Description

Returns an example wrapper using the active source parser's Prism language. The language is supplied for each item, avoiding mutable state in shared builders.

## Parameter(s)

- `Dox.SYNTAX eSyntax`: The active parser's syntax definition.

## Return(s)

- `table tWrapper`: Opening and closing HTML strings for the example.
