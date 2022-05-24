Type: UpdatePathfindingTilesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1/UpdatePathfindingTilesJob
	System.Void Execute()
		ulong local2 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ulong local6 = 0
		    System.Int32 7 = 7

		    .LogIfUnreasonable(7, local6) //(BoundsCheckSource source, Int32 guidHash)

		    Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		    System.Int32 length2 = .Length
		    System.Int64 local11 = 1
		    System.UInt32 local12 = local11 + 1

		    ..ctor()

		    System.Int32 length3 = .Length

		    .InitializeStartIndexes(length3) //(Int32 entityCount)

		    System.Int32 length4 = .Length

		    if (length4 > 0)

		        Unity.Entities.Entity item2 = .Item

		        System.Boolean boolean = .HasComponent(item2) //(Entity entity)

		        if (boolean != False)

		            ProjectM.TileData item3 = .Item

		            ProjectM.TileBlob value = .Value
		            ProjectM.Tiles.TileModelLayerEnum layer = value.Layer

		            System.Int32 int32 = .AddAndReturnIndex(layer) //(TileModelLayerEnum layer)
		            int32.m_value = item2
		        endif
                
		        local2 += 1

		        System.Int32 length5 = .Length
		    endif
            
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()

		    if (intersectingChunks <= 0)
                goto INSN_18203C0FD
            endif

		    System.Boolean boolean2 = this.TryGetCoreChunk()

		    if (boolean2 == False)
                goto INSN_18203C0D7
            endif

		    System.Boolean boolean3 = this.TryGetChunk()

		    Unity.Entities.DynamicBuffer`1<T> item4 = this.Item

		    Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.TerrainData> dynamicBuffer = this.Reinterpret<ProjectM.Pathfinding.TerrainData>()

		    Unity.Collections.NativeArray`1<T> nativeArray = this.AsNativeArray()
		    ulong local35 = 0

		    [instruction error - managed method being called is null]

		    Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> nativeArray2 = this.AsNativeArray(local35) //()

		    NativeArrayUtilities.ClearTileArrayBounds<ProjectM.Pathfinding.TerrainData>()
		    Unity.Collections.NativeArray`1<System.Boolean> writtenTiles = this.WrittenTiles

		    NativeArrayUtilities.ClearTileArrayBounds<System.Boolean>()
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum> currentChunkLayerTracker = this.CurrentChunkLayerTracker

		    NativeArrayUtilities.ClearTileArrayBounds<ProjectM.Tiles.TileModelLayerEnum>()

		    T item5 = .Item
		      = .
		      = .
		      = .

		    ProjectM.TilePosition tilePosition = ProjectM.TilePosition.GetTilePosition()
		    ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation
		     -= local2
		     -= local2
		    ulong local50 = 0

		    ProjectM.Tiles.TileRotation tileRotation2 = ProjectM.Tiles.TileUtility.SubtractTileRotation(local50, tileRotation) //(TileRotation sourceTileRotation, TileRotation tileRotationToSubtract)

		    ProjectM.BoundsMinMax boundsMinMax = local50.Rotate(tileRotation) //(TileRotation tileRotation)

		    this.WriteStaticEntitiesInLayer()

		    this.WriteStaticEntitiesInLayer()

		    this.WriteDynamicEntitiesInLayer()

		    this.WriteStaticEntitiesInLayer()

		    this.WriteStaticEntitiesInLayer()

		    this.WriteDynamicEntitiesInLayer()

		    this.WriteStaticEntitiesInLayer()

		    this.WriteStaticEntitiesInLayer()

		    this.WriteDynamicEntitiesInLayer()

		    this.WriteStaticEntitiesInLayer()

		    this.WriteStaticEntitiesInLayer()

		    this.WriteDynamicEntitiesInLayer()

		    if (tileRotation >= nativeArray)
                goto INSN_18203C0D7
            endif
		    System.Byte local114 = tileRotation.value__

		    if (tileRotation >= nativeArray)
                goto INSN_18203C0C6
            endif
		    System.Byte local116 = tileRotation.value__

		    System.Int32 int322 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex(local114, local116) //(Int32 x, Int32 y)

		    if (constant96 != 0)
                goto INSN_18203C0BC
            endif
		    ulong local119 = 0
		    System.Int64 local120 = 1

		    local114.Set()
		    int322.m_value = local114
		    int322. = local120

		    INSN_18203C0BC:
		    local114 += 1

		    INSN_18203C0C6:
		    tileRotation += 1

		    INSN_18203C0D7:
		    local114 += 1

		    INSN_18203C0FD:
		    throw new System.MissingMethodException()
		    nativeArray += 1

		    System.Int32 length6 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1/UpdatePathfindingTilesJob
	System.Void WriteStaticEntitiesInLayer(ProjectM.Tiles.TileModelLayerEnum layer, Unity.Entities.Entity chunkEntity, ProjectM.BoundsMinMax changeBoundsInChunkSpace, ProjectM.TilePosition terrainChunkTile, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> terrainDatas)

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Boolean boolean = .HasComponent(chunkEntity) //(Entity entity)

		    if (boolean != False)

		        ProjectM.Tiles.BakedPathfindingTileDataBoundsRef item = .Item

		        ProjectM.Tiles.BakedBoundsBlob value = .Value

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        this.WriteStaticEntitiesInLayer()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1/UpdatePathfindingTilesJob
	System.Void WriteStaticEntitiesInLayer(ProjectM.Tiles.TileModelLayerEnum layer, ProjectM.Tiles.BakedBoundsBlob& bakedBoundsBlob, Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedPathfindingTileData> bakedTilesModels, ProjectM.BoundsMinMax changeBoundsInChunkSpace, ProjectM.TilePosition terrainChunkTile, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> terrainDatas)
		ulong local8 = 0
		ulong local9 = 0

		bakedBoundsBlob.GetLayerStartAndCountWithinBounds()

		if (local8 != 0)
		    System.Int32 0 = 0

		    if ( < 0)

		        ProjectM.BoundsMinMax item = bakedBoundsBlob.Item

		        ProjectM.BoundsMinMax item2 = bakedBoundsBlob.Item

		        System.Boolean isEmpty = bakedBoundsBlob.IsEmpty()

		        if (isEmpty == False)
		            ulong local16 = 0

		            ProjectM.Tiles.TileRotation tileRotation = ProjectM.Tiles.TileUtility.AddTileRotation()

		            ProjectM.BoundsMinMax boundsMinMax = local16.Rotate()
		             += constant13
		             += constant17
		             += local8
		            local8 += constant17

		            T item3 = .Item

		            ProjectM.Tiles.TileRotation tileRotation2 = ProjectM.Tiles.TileUtility.AddTileRotation()

		            Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()
		             += int2

		            ProjectM.Tiles.TileDatas`1<ProjectM.PathfindingTileData> value = .Value

		            tileRotation2.Write()
		        endif
                
		         += 1
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1/UpdatePathfindingTilesJob
	System.Void WriteDynamicEntitiesInLayer(ProjectM.Tiles.TileModelLayerEnum layer, ProjectM.Tiles.TileModelLayerArrayInfo& dynamicLayerLocations, Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities, ProjectM.BoundsMinMax intersectionBounds, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> terrainDatas)
		ulong local7 = 0
		ulong local8 = 0

		dynamicLayerLocations.GetLayerStartAndCount()

		if (layer != constant9)
		    local8 += layer

		    if (local8 < local8)
		        local8 -= local8

		        T item = local8.Item

		        ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Intersection()

		        System.Boolean isEmpty = local8.IsEmpty()

		        if (isEmpty == False)

		            ProjectM.Tiles.TileModel item2 = .Item

		            if (item2 == 8)

		                T item3 = .Item
		                  = .

		                ProjectM.TileData item4 = .Item

		                ProjectM.TileBlob value = .Value

		                this.Write()
		            endif
                    
		             += 8

		            if (item2 == 8)
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1/UpdatePathfindingTilesJob
	System.Void Write(ProjectM.TilePosition tilePosition, ProjectM.Tiles.TileDatas`1<ProjectM.PathfindingTileData>& pathfindingTiles, ProjectM.BoundsMinMax dirtyBounds, ProjectM.Tiles.TileModelLayerEnum layer, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> terrainDatas)
		ulong local7 = 0
		ulong local8 = 0

		if ( > local7)

		    ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.PathfindingTileData> item = pathfindingTiles.Item
		    T data = item.Data

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()
		     += int2
		    int2 += tilePosition

		    System.Boolean boolean = data.Contains()

		    if (boolean != False)
		         -= 
		        tilePosition -= boolean
		        ulong local16 = 0

		        [instruction error - managed method being called is null]
		        Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum> currentChunkLayerTracker = this.CurrentChunkLayerTracker
		        currentChunkLayerTracker.m_Buffer = 

		        if (data != )
		        else
		        endif
                

		        data.Increment(local16) //(TerrainType terrainType)
		        boolean.m_value = data
		        boolean. = local16
		    endif
            
		    local8 += 1
		endif
        
		return


