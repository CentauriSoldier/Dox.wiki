# Dox.Builders.GitHubWiki.Methods.export

Parent: [Dox.Builders.GitHubWiki.Methods](API-Dox.Builders.GitHubWiki.Methods)

## Description

Writes a validated page manifest to Dox's existing output directory. Defaults to Home.md; an explicit safe filename renames the landing page. Matching files are overwritten; unrelated and obsolete files are not deleted. A filesystem failure can leave previously written pages and is reported.

## Parameter(s)

- `string pOutputPath`: Existing directory from Dox.setOutputPath.

- `string|nil sFilename`: Optional landing-page basename.

- `string sTitle`: Project title.

- `string sIntro`: Optional introduction.

- `table tData`: Prepared Wiki data.

- `Dox.PRISM ePrismTheme`: Unused HTML theme.

- `string sBannerURL`: Optional banner URL.

- `Dox.THEME ePageTheme`: Unused HTML theme.

- `Dox.SYNTAX eSyntax`: Source syntax.

## Return(s)

- `string pOut`: Written landing-page path.

- `string sOutput`: Landing-page Markdown for Dox.getOutput.
