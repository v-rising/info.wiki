Type: ShowTilePlacementSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTilePlacementSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawQuery = constant15

		Unity.Entities.World world2 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world2.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		this. = 1
		ProjectM.TileShaderSettings default = ProjectM.TileShaderSettings.Default
		this. = default
		  = .
		this. = 
		  = .
		this. = constant28
		this. = local11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTilePlacementSystem
	System.Void OnUpdateDrawGridSystem()
		ProjectM.Terrain.TerrainManager local1 = this._TerrainManager
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.TerrainChunkLookup local4 = .GetChunksAsync()
		ulong local5 = 0

		Unity.Jobs.JobHandle local6 = .Dependency
		ulong local7 = 0

		[instruction error - managed method being called is null]
		ulong local9 = 0

		base.set_Dependency()
		ulong local11 = 0
		ulong local12 = 0
		System.Int64 local13 = 1
		ulong local14 = 0

		Unity.Entities.World local15 = ProjectM.WorldUtility.FindWorld("Client_0", local13) //(String name, Boolean includeInactive)

		if (local15 != 0)

		    ProjectM.MouseWorldPositionSystem local16 = local15.GetExistingSystem<ProjectM.MouseWorldPositionSystem>()
		    System.Int64 local17 = 1
		    System.Single local18 = local16.MouseWorldPositionPlayerPlane.z
		else
		endif
        
		System.Int64 local19 = 3

		..ctor()

		ProjectM.DrawTileGridJob`1<TShowTileGrid> local20 = .CreateDrawGridJob()
		System.Int64 local21 = 1



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTilePlacementSystem
	static System.String GetText(ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Collections.NativeQueue`1<ProjectM.ShowTilePlacementSystem/HoverData> hoverDatas)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = hoverDatas.TryDequeue(local3) //(T& item)

		if (boolean != False)
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> _PrefabGuidToNameMap = prefabCollectionSystem._PrefabGuidToNameMap

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 == False)

		        Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		          = fixedString128.
		        System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		        System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		        System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		    else
		    endif
            
		      = local3.
		      = local3.
		      = local3.
		      = local3.
		      = local3.
		      = local3.
		      = local3.
		      = local3.
		      = local3.

		    System.String string = System.String.Format("{0}:
               {1} 
            
            ", boolean2, boolean2) //(String format, Object arg0, Object arg1)

		    System.String string2 = System.String.Concat("", string) //(String str0, String str1)

		    System.Boolean boolean3 = hoverDatas.TryDequeue()

		    if (boolean3 == False)
		    endwhile
            
		    goto INSN_1847DE24F
            
		    return string2

		    INSN_1847DE24F:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTilePlacementSystem
	static System.Void SetChunkPlacementColor(ProjectM.TilePosition tileModelPosition, ProjectM.PrefabGUID prefabGuid, ProjectM.Tiles.TileDatas2dArray`1<ProjectM.PlacementData>& placementTiles, ProjectM.BoundsMinMax tileModelWorldBounds, Unity.Mathematics.int2 mouseTile, Unity.Collections.NativeQueue`1/ParallelWriter<ProjectM.ShowTilePlacementSystem/HoverData> hoveredPlacementDatas, ProjectM.DrawTileGridJob`1/Instance<ProjectM.ShowTilePlacement> instanceData, ProjectM.DrawTileGridJob`1/TerrainChunkIntersection<ProjectM.ShowTilePlacement> intersection)
		System.Int32 local8 = prefabGuid.GuidHash
		ulong local9 = 0

		if ( > local9)

		    System.Boolean item = .Item

		    if (constant11 != 0)

		        ProjectM.PlacementData item2 = placementTiles.Item
		          = item2.
		        placementTiles.TileDatas = constant14
		        ProjectM.Tiles.PlacementTypeData requirements = item2.Requirements
		        placementTiles. = 
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = item2.Requirements.FloorFlags
		        placementTiles. = requirements
		        ProjectM.Tiles.PlacementTypeData restrictions = item2.Restrictions
		        placementTiles. = floorFlags
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags2 = item2.Restrictions.FloorFlags
		        placementTiles. = restrictions
		        ProjectM.Tiles.PlacementTypeData replaces = item2.Replaces
		        placementTiles. = floorFlags2
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags3 = item2.Replaces.FloorFlags
		        placementTiles. = replaces
		        ProjectM.Tiles.PlacementTypeData attachesTo = item2.AttachesTo
		        placementTiles. = floorFlags3
		        ProjectM.Tiles.PlacementTypeFloorFlags floorFlags4 = item2.AttachesTo.FloorFlags
		        placementTiles. = attachesTo
		        placementTiles. = floorFlags4

		        Unity.Mathematics.int2 worldTileFromLocalIndex = placementTiles.GetWorldTileFromLocalIndex(local9) //(Int32 localIndex)
		        ProjectM.Tiles.TileRotation tileRotation = tileModelPosition.TileRotation

		        Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition(worldTileFromLocalIndex, tileRotation) //(int2 tile, TileRotation tileRotation)
		         += int2
		         += int2

		        System.Boolean boolean = .Contains()

		        if (boolean != False)
		             += 24

		            System.Boolean boolean2 = .Contains()

		            if (boolean2 != False)

		                System.Boolean boolean3 = .TryGetTextureIndexFromWorldTile()

		                if (boolean3 != False)

		                    if (constant15 == local9)

		                        if (local28 == local9)
		                              = local9.
		                              = local9.
		                              = local9.
		                              = local9.
		                              = local9.
		                              = local9.
		                              = local9.
		                              = local9.
		                              = local9.

		                            .Enqueue()
		                        endif
                                

		                        if (boolean3 == True)
                                    goto INSN_1847DF0A8
                                endif

		                        [instruction error - managed method being called is null]
		                    endif
                            
		                endif
                        
		                local9 += 1
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTilePlacementSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTilePlacementSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


