# Dox.Builders.PulsarLua.Package.build

Parent: [Dox.Builders.PulsarLua.Package](API-Dox.Builders.PulsarLua.Package)

## Description

Creates a dependency-free stored ZIP containing a project-named Pulsar package. It does not install or modify editor packages.

## Parameter(s)

- `string sName`: Filesafe package directory name.

- `string sManifest`: Package manifest JSON.

- `string sData`: Completion data JSON.

## Return(s)

- `string sArchive`: Binary ZIP bytes.
