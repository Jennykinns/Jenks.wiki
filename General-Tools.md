## Creating/Setting an asset or shot.

Setting an asset (or shot) lets the pipeline know where to look for files. For the modelling, lookdev and rigging stages you'll always need to have an asset set before using most tools and similarly, a shot set for animation and lighting.

Creating a new asset is an easy process - just go to ```Set Asset``` then click the ```New Asset``` button in the lower-left corner, enter a name, and BOOM... all done, all the necessary directories get automatically created.

Creating a new shot is the exact same (except go to ```Set Shot``` instead). There is also another optional stage of adding the shot range. To do this, simply add a new entry to the ```shotRanges``` file located in ```<ProjectName>/shots```.
```
{
    "ShotNameHere": [
        1,
        50
    ]
}
```



## Magical Renamer: Reloaded
Blah Blah, how to use it...


## Other General Tools

### Load Custom Node Plugins

### Remove All References

### Reload References
