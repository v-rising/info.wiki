Type: ProjectM.Tiles.TileModelConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Nested Types:
		ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData
		ProjectM.Tiles.TileModelConversionSystem/<>c__DisplayClass0_0

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C32990
		Ram Offset 0x182c33b90
		Virtual Method Slot: 13

	Method: GetOrCacheTileData:
		Accessibility: Private
		Return Type: ProjectM.TileData
		File Offset 0x02C32390
		Ram Offset 0x182c33590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelComponent
			Type: ProjectM.Tiles.TileModelComponent
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: tileHeightConversion
			Type: ProjectM.Tiles.TileHeightsConversionSystem
			Default Value: 
		Parameter 3:
			Name: tileDataBlobCache
			Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID, ProjectM.TileData>
			Default Value: 
	Method: CreateTileBlobData:
		Accessibility: Public
		Return Type: ProjectM.TileData
		File Offset 0x02C31940
		Ram Offset 0x182c32b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileData
			Type: ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 3:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
		Parameter 4:
			Name: restrictionAreaBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 5:
			Name: tempAllocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: BlobifyTileDataArray:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02311FA0
		Ram Offset 0x1823131a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blobBuilder
			Type: Unity.Entities.BlobBuilder
			Default Value: 
		Parameter 1:
			Name: tileDatas
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<TileDataType>>
			Default Value: 
		Parameter 2:
			Name: tileType
			Type: ProjectM.TileType
			Default Value: 
		Parameter 3:
			Name: blobDataFieldRef
			Type: ProjectM.Tiles.TileDatas`1<TileDataType>
			Default Value: 
		Parameter 4:
			Name: allIncludedTileTypes
			Type: ProjectM.TileType
			Default Value: 
	Method: BlobifyTileDataArray2d:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02311C20
		Ram Offset 0x182312e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blobBuilder
			Type: Unity.Entities.BlobBuilder
			Default Value: 
		Parameter 1:
			Name: tileDatas
			Type: Unity.Collections.NativeArray`1<ProjectM.Tiles.TileDatas2dArray`1/TempDataStruct<TileDataType>>
			Default Value: 
		Parameter 2:
			Name: localBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: tileType
			Type: ProjectM.TileType
			Default Value: 
		Parameter 4:
			Name: blobDataFieldRef
			Type: ProjectM.Tiles.TileDatas2dArray`1<TileDataType>
			Default Value: 
		Parameter 5:
			Name: allIncludedTileTypes
			Type: ProjectM.TileType
			Default Value: 
	Method: ConvertTileDataComponent:
		Accessibility: Private
		Return Type: ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData
		File Offset 0x02C30120
		Ram Offset 0x182c31320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: tileDatasComponent
			Type: ProjectM.Tiles.TileDatasComponent
			Default Value: 
		Parameter 2:
			Name: tileHeightConversion
			Type: ProjectM.Tiles.TileHeightsConversionSystem
			Default Value: 
	Method: GetBoundsForTiles:
		Accessibility: Private
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x02312780
		Ram Offset 0x182313980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tiles
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<T>>
			Default Value: 
	Method: TryAddData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023138C0
		Ram Offset 0x182314ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<T>>
			Default Value: 
		Parameter 1:
			Name: tiles
			Type: System.Collections.Generic.List`1<Unity.Mathematics.int2>
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.Tiles.ITileData
			Default Value: 
	Method: TryAddData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02314400
		Ram Offset 0x182315600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: Unity.Collections.NativeArray`1<ProjectM.Tiles.TileDatas2dArray`1/TempDataStruct<T>>
			Default Value: 
		Parameter 1:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 2:
			Name: tiles
			Type: System.Collections.Generic.List`1<Unity.Mathematics.int2>
			Default Value: 
		Parameter 3:
			Name: data
			Type: ProjectM.Tiles.ITileData
			Default Value: 
	Method: TryExpandBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02314C80
		Ram Offset 0x182315e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: tiles
			Type: System.Collections.Generic.List`1<Unity.Mathematics.int2>
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.Tiles.ITileData
			Default Value: 
	Method: TryAddHeights:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C32BB0
		Ram Offset 0x182c33db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: gameplayHeightTiles
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>
			Default Value: 
		Parameter 2:
			Name: terrainHeightTiles
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>
			Default Value: 
		Parameter 3:
			Name: tileHeightConversion
			Type: ProjectM.Tiles.TileHeightsConversionSystem
			Default Value: 
	Method: AddTileDataEntityComponents:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2FE60
		Ram Offset 0x182c31060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: tileData
			Type: ProjectM.TileData
			Default Value: 
	Method: AddTagComponentIfExists:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02311BF0
		Ram Offset 0x182312df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: allTileTypes
			Type: ProjectM.TileType
			Default Value: 
		Parameter 3:
			Name: expectedTileType
			Type: ProjectM.TileType
			Default Value: 
	Method: GetRestrictionAreaBounds:
		Accessibility: Private
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x02C32830
		Ram Offset 0x182c33a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelComponent
			Type: ProjectM.Tiles.TileModelComponent
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
