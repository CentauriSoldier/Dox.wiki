# Dox.Builders.GitHubWiki.Methods.refresh

Parent: [Dox.Builders.GitHubWiki.Methods](API-Dox.Builders.GitHubWiki.Methods)

## Description

Collects raw tags and navigation ancestors, validates case-insensitive filenames and resolves complete inheritdoc chains. Duplicate FQXNs, missing inheritance targets and cycles are rejected before file writes.

## Parameter(s)

- `table tBlocks`: Parsed documentation blocks.

- `function fProcessBlockItem`: Shared formatter; unused because raw tags are retained.

## Return(s)

- `table tData`: Sorted entries and name lookup, owned by this document.
