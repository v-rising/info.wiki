Type: UpdateLineOfSight


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem/UpdateLineOfSight
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ulong local6 = 0
		    System.Int32 8 = 8

		    .LogIfUnreasonable(8, local6) //(BoundsCheckSource source, Int32 guidHash)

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
                goto INSN_18469EB7F
            endif
		    System.Void* local31 = intersectingChunks.m_Buffer

		    System.Boolean boolean2 = this.TryGetCoreChunk()

		    if (boolean2 == False)
                goto INSN_18469EB71
            endif

		    System.Boolean boolean3 = this.TryGetChunk()

		    Unity.Entities.DynamicBuffer`1<T> item4 = this.Item

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = this.Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = this.AsNativeArray()
		    ulong local39 = 0

		    [instruction error - managed method being called is null]

		    Unity.Collections.NativeArray`1<System.Byte> nativeArray2 = this.AsNativeArray(local39) //()

		    NativeArrayUtilities.ClearTileArrayBounds<System.Byte>()
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum> currentChunkLayerTracker = this.CurrentChunkLayerTracker

		    NativeArrayUtilities.ClearTileArrayBounds<ProjectM.Tiles.TileModelLayerEnum>()

		    System.Byte item5 = .Item
		      = item5.
		      = item5.
		      = item5.

		    Unity.Collections.NativeArray`1<System.Byte> nativeArray3 = .AsNativeArray()
		     -= AsNativeArray
		    local1 -= AsNativeArray
		    ulong local54 = 0

		    ProjectM.Tiles.TileRotation tileRotation = ProjectM.Tiles.TileUtility.SubtractTileRotation()

		    ProjectM.BoundsMinMax boundsMinMax = local54.Rotate()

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
		    ulong local111 = 0

		    this.WriteStaticEntitiesInLayer()

		    this.WriteDynamicEntitiesInLayer()

		    INSN_18469EB71:

		    if (boolean2 != False)
                goto INSN_18469E500
            endif

		    INSN_18469EB7F:
		    local2 += 1

		    System.Int32 length6 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem/UpdateLineOfSight
	System.Void WriteStaticEntitiesInLayer(ProjectM.Tiles.TileModelLayerEnum layer, Unity.Entities.Entity chunkEntity, ProjectM.BoundsMinMax changeBoundsInChunkSpace, ProjectM.TilePosition terrainChunkTile, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<System.Byte> lineOfSightFlags)

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Boolean boolean = .HasComponent(chunkEntity) //(Entity entity)

		    if (boolean != False)

		        ProjectM.Tiles.BakedLineOfSightTileDataBoundsRef item = .Item

		        ProjectM.Tiles.BakedBoundsBlob value = .Value

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        this.WriteStaticEntitiesInLayer()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem/UpdateLineOfSight
	System.Void WriteStaticEntitiesInLayer(ProjectM.Tiles.TileModelLayerEnum layer, ProjectM.Tiles.BakedBoundsBlob& bakedBoundsBlob, Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedLineOfSightTiles> bakedTiles, ProjectM.BoundsMinMax changeBoundsInChunkSpace, ProjectM.TilePosition terrainChunkTile, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<System.Byte> lineOfSightFlags)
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

		            ProjectM.Tiles.TileDatas`1<ProjectM.LineOfSightTileData> value = .Value

		            tileRotation2.WriteLineOfSight()
		        endif
                
		         += 1
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem/UpdateLineOfSight
	System.Void WriteDynamicEntitiesInLayer(ProjectM.Tiles.TileModelLayerEnum layer, ProjectM.Tiles.TileModelLayerArrayInfo& dynamicLayerLocations, Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities, ProjectM.BoundsMinMax intersectionBounds, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<System.Byte> lineOfSightFlags)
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

		            if (item2 == 16)

		                T item3 = .Item
		                  = .

		                ProjectM.TileData item4 = .Item

		                ProjectM.TileBlob value = .Value

		                this.WriteLineOfSight()
		            endif
                    
		             += 8

		            if (item2 == 16)
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem/UpdateLineOfSight
	System.Void WriteLineOfSight(ProjectM.TilePosition tilePosition, ProjectM.Tiles.TileDatas`1<ProjectM.LineOfSightTileData>& lineOfSightTiles, ProjectM.BoundsMinMax dirtyBounds, ProjectM.Tiles.TileModelLayerEnum layer, Unity.Mathematics.int2 chunkTileOffset, Unity.Collections.NativeArray`1<System.Byte> lineOfSightFlags)
		ulong local7 = 0

		if ( > local7)
		    ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation

		    ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.LineOfSightTileData> item = lineOfSightTiles.Item
		    T data = item.Data

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()
		     += int2
		    int2 += constant7

		    System.Boolean boolean = .Contains()

		    if (boolean != False)
		         -= constant6
		        local15 -= constant6

		        [instruction error - managed method being called is null]
		        Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum> currentChunkLayerTracker = this.CurrentChunkLayerTracker
		        currentChunkLayerTracker.m_Buffer = 0

		        if (local17 != constant8)
		        else
		        endif
                
		    endif
            
		    local7 += 1
		endif
        
		return


