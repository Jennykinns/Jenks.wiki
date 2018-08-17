In order to keep files organised as well as for the scripts to perform various tasks automatically, the Maya project needs to be set up in a specific way.

## The Easy Method
The simple way to set this up is to extract the contents of 'templateProject.zip' located in the repository and rename to your own project name.

## The Manual Method
Alternatively you can manually create the folders necessary, the directory structure is as follows:

```
<ProjectName>
    assets
        rigScripts
    shots
        shotRanges [FILE]
    mayaProj
        assets
        autosave
        cache
        clips
        data
        images
        movies
        renderData
        sceneAssembly
        scenes
        scripts
        sound
        sourceimages
        Time Editor
    workspace.mel
```
### Assets
The Asset directory will be populated automatically by any assets that are made within the pipeline, each asset gets a directory structure like this:
```
<AssetName>
    lookDev
        Published
        WIP
    model
        Published
        WIP
    rig
        Published
        WIP
            controlShapes
            guides
            skin
    texture
        Published
            bump
            diff
            disp
            masks
            spc
            spcRough
            sss
        WIP
```

### Shots
Similarly the shots directory also gets populated automatically and has the following structure:
```
<ShotName>
    anim
        Playblasts
        Published
        WIP
    layout
        Published
        WIP
    lighting
        Published
        WIP
    nuke
    plates
        misc
        prep
        raw
        retime
        roto
        undistort
    renders

```

### workspace.mel
The contents of this file should be:
```
//Maya 2017 Project Definition

workspace -fr "fluidCache" "mayaProj/cache/nCache/fluid";
workspace -fr "images" "mayaProj/images";
workspace -fr "DXF_FBX" "mayaProj/data";
workspace -fr "offlineEdit" "mayaProj/scenes/edits";
workspace -fr "furShadowMap" "mayaProj/renderData/fur/furShadowMap";
workspace -fr "scripts" "mayaProj/scripts";
workspace -fr "DAE_FBX" "mayaProj/data";
workspace -fr "shaders" "mayaProj/renderData/shaders";
workspace -fr "furFiles" "mayaProj/renderData/fur/furFiles";
workspace -fr "OBJ" "mayaProj/data";
workspace -fr "alembicCache" "mayaProj/cache/alembic";
workspace -fr "FBX export" "mayaProj/data";
workspace -fr "furEqualMap" "mayaProj/renderData/fur/furEqualMap";
workspace -fr "atomExport" "mayaProj/data";
workspace -fr "DAE_FBX export" "mayaProj/data";
workspace -fr "DXF_FBX export" "mayaProj/data";
workspace -fr "movie" "mayaProj/movies";
workspace -fr "ASS Export" "mayaProj/data";
workspace -fr "move" "mayaProj/data";
workspace -fr "mayaAscii" "mayaProj/scenes";
workspace -fr "autoSave" "mayaProj/autosave";
workspace -fr "sound" "mayaProj/sound";
workspace -fr "atomImport" "mayaProj/data";
workspace -fr "mayaBinary" "mayaProj/scenes";
workspace -fr "timeEditor" "mayaProj/Time Editor";
workspace -fr "iprImages" "mayaProj/renderData/iprImages";
workspace -fr "FBX" "mayaProj/data";
workspace -fr "renderData" "mayaProj/renderData";
workspace -fr "fileCache" "mayaProj/cache/nCache";
workspace -fr "eps" "mayaProj/data";
workspace -fr "3dPaintTextures" "mayaProj/sourceimages/3dPaintTextures";
workspace -fr "translatorData" "mayaProj/data";
workspace -fr "mel" "mayaProj/scripts";
workspace -fr "particles" "mayaProj/cache/particles";
workspace -fr "scene" "mayaProj/scenes";
workspace -fr "sourceImages" "mayaProj/sourceimages";
workspace -fr "furImages" "mayaProj/renderData/fur/furImages";
workspace -fr "clips" "mayaProj/clips";
workspace -fr "animExport" "mayaProj/data";
workspace -fr "depth" "mayaProj/renderData/depth";
workspace -fr "sceneAssembly" "mayaProj/sceneAssembly";
workspace -fr "teClipExports" "mayaProj/Time Editor/Clip Exports";
workspace -fr "ASS" "mayaProj/data";
workspace -fr "audio" "mayaProj/sound";
workspace -fr "bifrostCache" "mayaProj/cache/bifrost";
workspace -fr "Alembic" "mayaProj/data";
workspace -fr "diskCache" "mayaProj/data";
workspace -fr "illustrator" "mayaProj/data";
workspace -fr "templates" "mayaProj/assets";
workspace -fr "animImport" "mayaProj/data";
workspace -fr "OBJexport" "mayaProj/data";
workspace -fr "furAttrMap" "mayaProj/renderData/fur/furAttrMap";
```

### shotRanges file
A json file that contains the frame range of each shot (updating the contents is optional, but it's still a good idea to add the file - just in case).
```
{
    "ShotNameHere": [
        1,
        50
    ]
}
```