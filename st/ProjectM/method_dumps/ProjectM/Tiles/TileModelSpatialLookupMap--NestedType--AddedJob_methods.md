Type: AddedJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap/AddedJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 2 = 2

		..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TilePosition> tilePositionType = this.TilePositionType

		Unity.Collections.NativeArray`1<ProjectM.TilePosition> nativeArray2 = .GetNativeArray<ProjectM.TilePosition>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds> tileBoundsType = this.TileBoundsType

		Unity.Collections.NativeArray`1<ProjectM.TileBounds> nativeArray3 = .GetNativeArray<ProjectM.TileBounds>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileData> tileDataType = this.TileDataType

		Unity.Collections.NativeArray`1<ProjectM.TileData> nativeArray4 = .GetNativeArray<ProjectM.TileData>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileModelSpatialData> spatialDataType = this.SpatialDataType

		Unity.Collections.NativeArray`1<ProjectM.TileModelSpatialData> nativeArray5 = .GetNativeArray<ProjectM.TileModelSpatialData>()

		while (local5 < constant37)
		    System.Int32 0 = 0
		    local5 += local5

		    ProjectM.TileBlob value = .Value
		    ProjectM.TileType tileTypes = value.TileTypes

		    .Clear()

		    ProjectM.Tiles.TileModelSpatialLookupShared.GetOverlappingCells()

		    System.Int32 length = .Length

		    if (local5 < length)

		        ProjectM.Tiles.TileModelSpatialCell item = .Item
		        System.Int32 local26 = item.Union

		        .Add()
		        local5 += 1
		    endif
            
		    local5 += 1
		endwhile
        

		.Dispose()

		if (local27 != 0)
            goto INSN_1847C6A85
        endif
		return

		INSN_1847C6A85:


