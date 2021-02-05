In Cormas, a model is composed of different files (grouped into a folder labeled with the model name):

- Smalltalk code (pcl or pst files)
- maps files. Maps files are ASCII files encoded with ESRI: https://en.wikipedia.org/wiki/Esri_grid
- [cells](../Cells:-directory-with-environment-definition-files) directory.
- optionally environments files. This file format is overridden by the cells directory, but it is still possible to convert from an env file into a cells directory. These files use the following syntax:

```
dimensions	[numCols numLines]
cloture	[torroidal or closed]
connexite	[eight or four or six]
backgroundColor	[r g b]
attributs	[attr1_name(att1_type) attr2_name(att2_type) .....]biomass(Number)
[cell1_att1_value, cell1_att2_value ...]
[cell2_att1_value, cell2_att2_value ...]
[cell3_att1_value, cell3_att2_value ...]
[until last cell .... last cell id is equal to numCols * numLines] 
```

Example:

```
dimensions	30 30
cloture	closed
connexite	four
delimiteur	0
attributs	state(Symbol) cpt(Number)
vide,0
boise,0
vide,0
vide,0
vide,0
vide,0
boise,0
vide,0
```