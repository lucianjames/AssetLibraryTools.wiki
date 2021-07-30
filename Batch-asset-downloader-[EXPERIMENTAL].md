# Batch asset downloader [EXPERIMENTAL]
The batch asset downloader is a great way to get a basic library of materials (and some models) downloaded quickly based on some simple filters. It downloads assets from ambientcg.com, which are all CC0.

## Save location:
Downloaded files will be saved to the directory selected here

## Keyword filter
Assets will be filtered down to only assets that contain a keyword entered here in their name, not case sensitive. Leave blank for no filter

## Attribute filter
* None
* 1K-JPG
* 2K-JPG
* 4K-JPG
* 8K-JPG
* 1K-PNG
* 2K-PNG
* 4K-PNG
* 8K-PNG

Assets will be filtered down to only assets that have the attribute selected here. Leave as None for no filter

Note that the attributes listed in the menu are not all the attributes that exist in the asset data file (need to make advanced mode for selecting from the many other attributes, and add a couple more to the basic attribute filter menu)

## Extension filter
* None
* ZIP
* OBJ
* EXR
* SBSAR

Assets will be filtered down to only assets with the selected file extension. Leave as None for no filter.

##
### Unzip downloaded zip files
Automatically unzip all zip files downloaded by the script
### Delete zip files after they have been unzipped
Deletes ZIP files after they have been unzipped, only deletes the ZIP files if they have been unzipped
### Dont download files which already exist
Skips files which are already present in the selected save location

##
### Terminal:
* cmd
* gnome-terminal
 
Chooses which terminal to use to execute the python file ALT_CC0AssetDownloader.py

##
### Run script:
This button starts the function OT_AssetDownloaderOperator.execute()