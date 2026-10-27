# Dox.Builders.DoxBuilder.Methods.build

Parent: [Dox.Builders.DoxBuilder.Methods](API-Dox.Builders.DoxBuilder.Methods)

## Description

This is the build method that does the heavy lifting in building the output file.

After the basic *this* and *cdat* parameters, this method must accept the following parameters in the following order:

1. *(string)* **sTitle** The title of the documentation project.

2. *(string or nil)* **vIntro** The (optional) intro page code. If not provided here, the intro will be the default provided by Dox.

3. *(table)* **tFinalizedData** Dox's finalized data used to build the output document.
The finalized data table has keys of strings whose values are strings. The table is a heirarchical list of fqxn's (Fully Qualified Dox Names). The data for each item is stored in the ***__call*** metamethod. To extract the data from a given index, simply call it. A string will be returned containing the item's data.
