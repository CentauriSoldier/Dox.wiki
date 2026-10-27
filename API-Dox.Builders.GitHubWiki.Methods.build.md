# Dox.Builders.GitHubWiki.Methods.build

Parent: [Dox.Builders.GitHubWiki.Methods](API-Dox.Builders.GitHubWiki.Methods)

## Description

Builds a complete page manifest without filesystem side effects. HTML theme settings are ignored; code language comes from the parser syntax.

## Parameter(s)

- `string sTitle`: Project title.

- `string sIntro`: Optional HTML or Markdown introduction.

- `table tData`: Prepared Wiki entries.

- `Dox.PRISM ePrismTheme`: Unused HTML theme.

- `string sBannerURL`: Optional banner image.

- `Dox.THEME ePageTheme`: Unused HTML theme.

- `Dox.SYNTAX eSyntax`: Parser syntax.

## Return(s)

- `table tFiles`: Filename-to-content map; export controls the home filename.
