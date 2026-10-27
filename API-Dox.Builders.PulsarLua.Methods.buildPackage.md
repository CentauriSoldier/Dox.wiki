# Dox.Builders.PulsarLua.Methods.buildPackage

Parent: [Dox.Builders.PulsarLua.Methods](API-Dox.Builders.PulsarLua.Methods)

## Description

Creates a project-named ZIP ready to unpack into Pulsar's packages directory. The installed Lua provider supplies completion UI and inference.

## Parameter(s)

- `string sTitle`: Project title used for the package name.

- `table tData`: Prepared completion definitions.

## Return(s)

- `string sZIP`: ZIP bytes.

- `string sName`: Generated package directory name.
