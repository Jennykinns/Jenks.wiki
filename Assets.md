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
Ideally the ```Published``` directory should be clean and only contain the exported files, however ```WIP``` can contain any files in any structure (except rigging, more on that later)