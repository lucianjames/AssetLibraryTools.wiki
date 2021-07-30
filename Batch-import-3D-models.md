# Batch import 3D models
The batch 3D model importer can be handy for importing lots of 3D model files of various filetypes at once


### Import directory:
The import directory is where 3D models are imported from.
**Sub-folders are checked recursively**

### Import models:
This button starts the function OT_ImportModels.execute()

## Import options:

### Model options:
* Hide models after import
  * This option will hide models individually straight after they are imported, this can prevent lag from high polycount in the viewport

### Search for and import the following filetypes:
* Import FBX files
* Import GLTF files
* Import OBJ files
* Import X3D files

These options allow the user to control which types of 3D models are imported. For example, a user may not want to import FBX files, they can uncheck "Import FBX" to do this.