# Dox.Builders.DoxBuilder.Methods.export

Parent: [Dox.Builders.DoxBuilder.Methods](API-Dox.Builders.DoxBuilder.Methods)

## Description

Builds and writes one file. Subclasses may override this method for multiple files; Dox owns the destination directory. The directory must already exist.

## Parameter(s)

- `string pOutputPath`: Existing output directory.

- `string|nil sFilename`: Optional filename without an extension; invalid names retain the existing title/default fallback.

- `string sTitle`: Project title.

- `string sIntro`: Project introduction.

- `table tFinalizedData`: This builder's refreshed data.

- `Dox.PRISM ePrismTheme`: HTML code theme.

- `string sBannerURL`: Optional banner.

- `Dox.THEME ePageTheme`: HTML page theme.

- `Dox.SYNTAX eSyntax`: Source-language syntax.

## Return(s)

- `string pOut`: Written file path.

- `string sOutput`: Written content, used by Dox.getOutput.
