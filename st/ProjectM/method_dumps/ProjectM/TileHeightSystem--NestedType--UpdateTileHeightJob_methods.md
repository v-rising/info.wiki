Type: UpdateTileHeightJob


	Generated Pseudocode:

	Declaring Type: ProjectM.TileHeightSystem/UpdateTileHeightJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ulong local6 = 0
		    System.Int32 14 = 14

		    .LogIfUnreasonable(14, local6) //(BoundsCheckSource source, Int32 guidHash)

		    Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()

		    if (intersectingChunks > 0)

		        System.Boolean boolean = this.TryGetCoreChunk()

		        if (boolean != False)
		              = this.
		              = this.

		            this.UpdateHeights<ProjectM.Terrain.ChunkBaseTerrainHeights, ProjectM.Terrain.ChunkTerrainHeights>()
		              = this.
		              = this.

		            this.UpdateHeights<ProjectM.Terrain.ChunkBaseGameplayHeights, ProjectM.Terrain.ChunkGameplayHeights>()
		        endif
                
		        local2 += 1
		        local2 += 24
		    endif
            
		    throw new System.MissingMethodException()
		    local2 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TileHeightSystem/UpdateTileHeightJob
	System.Void UpdateHeights(Unity.Entities.Entity chunkEntity, Unity.Entities.BufferFromEntity`1<TBaseHeights> getBaseHeights, Unity.Entities.BufferFromEntity`1<THeights> getHeights, ProjectM.Terrain.TerrainChunk/Intersection intersection, Unity.Collections.NativeList`1<Unity.Entities.Entity> spatialEntities, System.Boolean terrainHeights)
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean local9 = getHeights.HasComponent(chunkEntity) //(Entity entity)

		if (local9 != False)
		      = local9.

		    System.Boolean local10 = getBaseHeights.HasComponent(chunkEntity) //(Entity entity)

		    if (local10 != False)
		          = local10.

		        Unity.Entities.DynamicBuffer`1<T> local11 = .Item
		          = local11.

		        Unity.Entities.DynamicBuffer`1<T> local12 = .Item
		          = local12.

		        Unity.Entities.DynamicBuffer`1<U> local13 = .Reinterpret()

		        Unity.Collections.NativeArray`1<T> local14 = .AsNativeArray()



	Generated Pseudocode:

	Declaring Type: ProjectM.TileHeightSystem/UpdateTileHeightJob
	System.Void UpdateHeights(ProjectM.Tiles.TileDatas`1<ProjectM.TileHeightData>& heightTiles, Unity.Collections.NativeArray`1<System.UInt16> chunkHeights, ProjectM.TilePosition tilePosition, ProjectM.BoundsMinMax dirtyBounds, Unity.Mathematics.int2 chunkTileOffset, System.Single entityHeight)
		ulong local7 = 0

		if ( > local7)
		    ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation

		    ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData> item = heightTiles.Item
		    T data = item.Data

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()
		     += int2
		    int2 += constant7

		    System.Boolean boolean = .Contains()

		    if (boolean != False)
		         -= constant5
		        local14 -= constant5

		        [instruction error - managed method being called is null]
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.UInt16 uInt16 = ProjectM.Terrain.HeightOptimization.Compress()
		    endif
            
		    local7 += 1
		endif
        
		return


