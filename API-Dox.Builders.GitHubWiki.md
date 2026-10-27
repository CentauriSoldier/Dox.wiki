# Dox.Builders.GitHubWiki

Parent: [Dox.Builders](API-Dox.Builders)

## Description

Builds GitHub Wiki Markdown from raw Dox blocks. Produces Home, a sidebar and one page per FQXN, including navigation-only ancestors. Export writes into the existing directory selected by Dox.setOutputPath; it does not publish or delete files.

## Example

```lua
local oDocument = DoxLua("MyProject");
oDocument.setOutputPath("wiki");
oDocument.importFiles({"MyLibrary.lua"});
oDocument.setBuilder(Dox.BUILDER.GITHUB_WIKI);
oDocument.export(); --writes wiki/Home.md and linked pages
```

## Members

- [Dox.Builders.GitHubWiki.Constructor](API-Dox.Builders.GitHubWiki.Constructor)

- [Dox.Builders.GitHubWiki.Functions](API-Dox.Builders.GitHubWiki.Functions)

- [Dox.Builders.GitHubWiki.Markdown](API-Dox.Builders.GitHubWiki.Markdown)

- [Dox.Builders.GitHubWiki.Methods](API-Dox.Builders.GitHubWiki.Methods)
