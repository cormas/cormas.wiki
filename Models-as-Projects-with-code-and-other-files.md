# Diagram 

[High level diagram]( https://app.diagrams.net/#G13ps1T088mGZ2uoKdOXgxri49w9vWvC1O)

# Current state

Currently the available CORMAS models in Pharo are provided by the CORMAS installation itself, there are no models contributed by community so far. We could say these are built-in models. For each installation of Pharo CORMAS, they are placed inside the pharo-local/iceberg/cormas/cormas/assets/models/ directory but they are also loaded in the Image as part of a standard installation through Metacello default group.

- A model, in a file, consists of a single .st file, and it may or not be "linked" to resources such as data/, maps/ and video/ contained in sub-directories where the .st resides. To open a built-in model from a file, the user should select Open -> Local disk -> Select the name of the model -> Browse to the location in disk.
- A model, in the image, consists of a single class prefixed with CM, and it is not "linked" to resources such as data, maps, and video. To open a built-in model from the image, the user should select Open -> Local image -> Select the name of the model -> Select the prefixed model class.

Also, maintaining two parallel repositories of models could be confusing.

While having built-in models already loaded into an image is convenient for CORMAS developers, it may not be a standard way of working for users in most end-user applications where the meta-data and resources are readable without the need to load/parse a complete model. Besides, the current situation presents the following issues:

- The location of models are not really intuitive for a non-CORMAS developer. If an user wants to add a map file to a built-in model, for example, then he has to navigate to the correct CORMAS installation directory, under iceberg directories, and figure out what is the directory of the model he wants to modify.
- Models should not depend of a specific installation of CORMAS. If an user deletes its CORMAS directory, the models done or modified in that installation are lost too, if they were not copied outside the pharo-iceberg subdirectories.
- Currently there is no way to query for the model version from a open dialog window, unless the user manually named the file with a version identifier, or scans inside a .st file for the model version method.

Summarizing: CORMAS in Pharo has no good support for "user models" yet. Either the ones to be copied from built-in ones, or the ones to be created from scratch.

# Proposed solution

- To solve this problem we propose to use project-based usage of CORMAS, without losing the ability to import models directly through the main UI. This will also enable us to preview models from an open dialog window, and to manage versions in an easier way.
  - The user-models are independent of a specific CORMAS installation, so they are preserved between different CORMAS versions or installations. If the user uninstall CORMAS or deletes the application directory, then models are preserved unless specifically are selected for removal.
  - The user models could even be easily located through different CORMAS installations through a standard location under the <home directory>/CORMAS.
  - The built-in models could be considered as baseline models and in that case should be read-only in their original location to ensure stability during testing and prevent errors pushed from Git commits. If the user wants to save a modified copy of a built-in model, such as ECEC, then he should use Save As... pointing to the default standard location for user-models.

# Project file format and structure

- Users are interested in modifying meta-data from outside Pharo, preferably in a textual file format. We chose the STON format due to its simplicity. To support this issue, we propose to establish a project-file as a ZIP file with the following structure:

```bash
- diagrams/        - For example UML class diagrams.
- doc/             - Documentation related to the model in Microdown format.
- dumps/           - Serialization of full organization of the current state of the simulation (point in time). Fuel format.
- inputs/          - Input files (input parameters, example: time series data like db of climate).
- maps/            - For GIS support and the .cells files of the spatial grid (see [External-files])
- old_versions/    - Older model versions in .st files
- outputs/         - Output files
- video/
- metadata.ston    - Information about the project in STON (Dictionary) format.
- model.st         - Current model (most up to date for the project) in Smalltalk chunk format.
```

## Metadata in a project

- Currently model metadata is kept in class methods contained in .st files. This includes:
  - Author(s) information: name, e-mail
  - Date
  - Comments

But more metadata could be added such as:

- Language used in the model.
- Supported CORMAS versions (or minimum CORMAS version supported by the project).
- OS environment used to build the project.
- Pharo environment used to build the project.
- Stars/Ranking.
- Links to related projects.
- It is a demo project (shipped with CORMAS installation).

# How to migrate models in the image to CORMAS project files.

- If any of these steps fails for whatever reason, please open an issue.
- Please make sure you have a clean installation of CORMAS for reproducibility.
- With all the models of interest loaded into your image, evaluate:

```smalltalk
CMModel2ProjectMigrator new buildProjects.
```

- That should generate one ZIP file for each model. Now evaluate: 

```smalltalk
| baseLocation demosPath prefPath |

baseLocation := CMApplicationPreferences settingBaseLocation asFileReference.
demosPath := baseLocation / 'demos'.
prefPath := baseLocation / 'preferences'.

demosPath ensureCreateDirectory.
prefPath ensureCreateDirectory.

(FileSystem workingDirectory allChildrenMatching: '*Model.zip') do: [ : modelRef |
	modelRef moveTo: demosPath ]
```

- Test with the CORMAS UI in File -> Open. 