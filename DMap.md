dmap is the command used to convert source map files (.map or blender exported .glb) to .proc and .cm files.

The rough code flow is as follows:


```c++
LoadDMapFile(mapFilename);
bool leaked = ProcessModels();

collisionModelManager->LoadMap(dmapGlobals.dmapFile, true );

RunAAS_f( args );
```

# LoadDMapFile

This function initialises the `dmapGlobals` structure.
it then loads the file via:

```c++
dmapGlobals.dmapFile = new idMapFile();
dmapGlobals.dmapFile->Parse( filename ) )
```

next the entities are processed:

```c++
for( i = 0 ; i < dmapGlobals.dmapFile->GetNumEntities() ; i++ )
{
    ProcessMapEntity( dmapGlobals.dmapFile->GetEntity( i ) );
}
```

Lights are then created `CreateMapLights( dmapGlobals.dmapFile );`
and finally the map bounds are calculated purely for logging purposes.

## idMapFile.Parse

Found in the file `idlib/MapFile.cpp`

This function looks for a file with the extension json, glb, gltf or map in that order.
In the case of glb, entities are loaded as follows:

```c++
GLTF_Parser gltf;
gltf.Load( fullName );
idMapEntity::GetEntities( gltf.currentAsset, entities, gltf.currentAsset->GetSceneId( gltf_MapSceneName.GetString() ) );
```
This is essentially all the Parse function does - it reads entities from a map file.

### GLTF load specifics
The gltf parser assigns any nodes whose name starts with 'BSP' or 'worldspawn.' to the worldspawn entity.

## ProcessMapEntity

This populates an element in `dmapGlobals.uEntities[]` based on the entity passed in.
For each primitive in the entity, depending on the type either `ParseBrush`, `ParsePatch` or `ParsePolygonMesh` is called. For gltf, ParsePolygonMesh will always be called.

### ParsePolygonMesh

```c++
static int ParsePolygonMesh( const MapPolygonMesh* mesh, int primitiveNum, int numPolygons )
```
 

