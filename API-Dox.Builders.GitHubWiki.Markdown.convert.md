# Dox.Builders.GitHubWiki.Markdown.convert

Parent: [Dox.Builders.GitHubWiki.Markdown](API-Dox.Builders.GitHubWiki.Markdown)

## Description

Converts static HTML descriptions to Markdown, preserving fenced and inline code. Handles headings, emphasis, lists, tables, links and images; drops script/style content and layout tags. Interactive controls and CSS behavior are not reproduced.

## Parameter(s)

- `string sText`: Source description or introduction.

- `function fLink`: Link-target resolver.

## Return(s)

- `string sMarkdown`: Converted content.
