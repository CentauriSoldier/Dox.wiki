# Dox.Methods.export

Parent: [Dox.Methods](API-Dox.Methods)

## Description

Refreshes the selected builder and delegates output to it. HTML writes one page, Pulsar Lua writes a ZIP, and GitHub Wiki writes Markdown pages. setOutputPath remains the only destination setting.

## Note

Pulsar packages require Lua 5.3 or newer. Unpack into Pulsar's packages folder and enable a Lua autocomplete provider.

## Parameter(s)

- `string|nil sFilename`: Optional output filename without its extension; GitHub Wiki defaults to Home.

## Return(s)

- `string pOut`: The written file path.
