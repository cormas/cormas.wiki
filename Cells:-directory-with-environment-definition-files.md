This page describes cells directory, which stores environment information.

In Cormas, environment information is stored in a directory with the `.cells` extension.
The cells directories are often located under the `assets/models/<model name>/maps/` directory.
A cells directory contains two kinds of files: `spaceModel.yml` and `<attribute name>.csv`.

### spaceModel.yml

The `spaceModel.yml` defines the structure of the space, such as dimensions, connectivity, and attributes.
The file is written in the [YAML](https://yaml.org/) format, which may look like:

```YAML
version: 0.0.1
dimensions: [40, 50]
closed: true
connectivity: eight
attributes:
 state: Symbol
 temperature: Number
```

Although YAML is a generic file format with a fairly complex syntax, `spaceModel.yml` uses only its small subset.
A simple `spaceModel.yml` can be seen as "a key-value pair for each line with indentation".

The first line in the above example declares that the file is in the format version 0.0.1.
Cormas will read this information to choose appropriate interpretation from the content.

The lines from the second through the fourth specify that the simulation space will be divided into 40x50 cells, each of which is connected with eight different directions (North, North East, East, South East, South, South West, West, and North West), and the entire space is enclosed by a boundary.
The `dimensions` is in the order of `[<number of cells>, <number of rows>]`.
The `connectivity` field can be set to either three, four, six, or eight (which does not imply that Cormas supports all those connectivities for now).

The `attributes` line may be followed by one or more pair(s) of an attribute name and its data type with indentation.
Possible data types are Symbol, Number, and Boolean.
The cells directory MUST have a corresponding file named `<attribute name>.csv` for each attribute described in the next section.

### CSV files

A CSV file contains values of the cells' attribute.
Each line in the CSV file corresponds to a row of cells in the space.
Values are separated by commas in a line.
A CSV file for an attribute typed as Symbol in [5, 10] gridded cells may look as follows.

```
alive,dead,dead,dead,dead,dead,dead,dead,alive,alive
dead,dead,dead,alive,dead,alive,dead,dead,dead,dead
dead,dead,dead,alive,alive,dead,dead,dead,dead,dead
dead,dead,dead,dead,alive,dead,dead,dead,dead,dead
dead,alive,dead,dead,dead,alive,alive,dead,dead,dead
```