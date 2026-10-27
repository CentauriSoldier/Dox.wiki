# Dox.Builders.GitHubWiki.Functions.FormatEntry

Parent: [Dox.Builders.GitHubWiki.Functions](API-Dox.Builders.GitHubWiki.Functions)

## Description

Formats ordered tags, preserving repeated sections and inherited content. Utility metadata is excluded; code examples retain the parser's language.

## Parameter(s)

- `table tEntry`: Resolved documentation entry.

- `table tEntries`: Complete FQXN lookup.

- `string sLanguage`: Source-language identifier.

## Return(s)

- `string sContent`: Markdown documentation sections.
