# Batch import PBR texture sets as simple materials
The batch PBR texture importer is a really fast way of setting up an incredibly large amount of materials very quickly, with control over what textures are imported and what settings to apply to imported materials

### Import directory:
The import directory is where texture sets are imported from.

The structure of files needs to be laid out like this:

`selected_import_directory/material_name/material_textures.png`

### Import PBR textures:
This button starts the function OT_ImportPbrTextureSets.execute()

## Import options:

### Import PBR textures
Pressing this button will start the process of batch importing textures as materials

### Material settings:

* Use fake user
  * Adds a fake user to every imported material, fake users prevent blender from removing that data from the blend file when the file is closed.

* Use real displacement
  * Enables geometry displacement via the displacement node on every imported material


### Import the following textures into materials (if found):


* Import diffuse
* Import SSS
* Import metallic
* Import specularity
* Import roughness
* Import emission
* Import alpha
* Import normal
* Import displacement

These options allow the user to control which types of texture are imported into materials. For example, a user may not want to import displacement maps, they can uncheck "Import displacement" to do this.