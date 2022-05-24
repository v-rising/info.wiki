Type: RemovedJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap/RemovedJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 2 = 2

		..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileModelSpatialData> spatialDataType = this.SpatialDataType

		Unity.Collections.NativeArray`1<ProjectM.TileModelSpatialData> nativeArray2 = .GetNativeArray<ProjectM.TileModelSpatialData>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileData> tileDataType = this.TileDataType

		Unity.Collections.NativeArray`1<ProjectM.TileData> nativeArray3 = .GetNativeArray<ProjectM.TileData>()

		while (local5 < constant27)
		    System.Int32 0 = 0

		    ProjectM.TileBlob value = .Value

		    ProjectM.BoundsMinMax boundsMinMax = ProjectM.TileBounds.LocalToWorldBounds()

		    ProjectM.TileBlob value2 = .Value
		    ProjectM.TileType tileTypes = value2.TileTypes

		    .Clear()

		    ProjectM.Tiles.TileModelSpatialLookupShared.GetOverlappingCells()

		    System.Int32 length = .Length

		    if (local5 < length)

		        ProjectM.Tiles.TileModelSpatialCell item = .Item
		        Unity.Collections.NativeMultiHashMap`2<ProjectM.Tiles.TileModelSpatialCell,ProjectM.Tiles.TileModelSpatialEntity> lookupMap = this.LookupMap
		        System.Int32 local27 = item.Union

		        Unity.Collections.NativeHashMapExtensions.Remove<ProjectM.Tiles.TileModelSpatialCell, ProjectM.Tiles.TileModelSpatialEntity>()
		        local5 += 1
		    endif
            
		    local5 += 1
		endwhile
        

		.Dispose()

		if (local28 != 0)
            goto INSN_1847C9530
        endif
		return

		INSN_1847C9530:


