dmap is the command used to convert source map files (.map or blender exported .glb) to .proc and .cm files.

The rough code flow is as follows:


```
LoadDMapFile(mapFilename)
bool leaked = ProcessModels()

collisionModelManager->LoadMap(dmapGlobals.dmapFile, true )

RunAAS_f( args )
```


