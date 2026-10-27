# Dox.Builders.GitHubWiki.Functions.PageName

Parent: [Dox.Builders.GitHubWiki.Functions](API-Dox.Builders.GitHubWiki.Functions)

## Description

Creates a deterministic portable page name. Unsafe UTF-8 bytes and literal tildes are hex-encoded; a fixed prefix reserves Home and sidebar names.

## Parameter(s)

- `string sName`: Fully qualified documentation name.

## Return(s)

- `string sPage`: Wiki page basename.
