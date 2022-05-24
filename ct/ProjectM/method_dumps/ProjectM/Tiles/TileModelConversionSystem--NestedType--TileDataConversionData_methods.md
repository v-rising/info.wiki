Type: TileDataConversionData


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData
	System.Void Dispose()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>>()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas2dArray`1/TempDataStruct<ProjectM.PlacementData>>()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.SurfaceFluffData>>()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.LineOfSightTileData>>()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.PathfindingTileData>>()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>()

		this.DisposeIfExists<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CastleAreaTileData>>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData
	System.Void DisposeIfExists(Unity.Collections.NativeList`1<T>& list)

		System.Boolean isCreated = list.IsCreated

		if (isCreated != False)
		      = list.

		    list.Dispose()
		endif
        
		ulong local3 = 0
		list.m_ListData = local3
		list. = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData
	System.Void DisposeIfExists(Unity.Collections.NativeArray`1<T>& array)

		System.Boolean isCreated = array.IsCreated

		if (isCreated != False)
		      = array.
		    throw new System.MissingMethodException()
		endif
        
		ulong local4 = 0
		array.m_Buffer = local4
		array. = local4
		return


