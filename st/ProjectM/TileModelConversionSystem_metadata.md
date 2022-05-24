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
		File Offset 0x04BC5930
		Ram Offset 0x184bc6530
		Virtual Method Slot: 13

	Method: GetOrCacheTileData:
		Accessibility: Private
		Return Type: ProjectM.TileData
		File Offset 0x04BC5330
		Ram Offset 0x184bc5f30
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
		File Offset 0x04BC48E0
		Ram Offset 0x184bc54e0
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
		File Offset 0x01D81760
		Ram Offset 0x181d82360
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
		File Offset 0x01D813E0
		Ram Offset 0x181d81fe0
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
		File Offset 0x04BC30C0
		Ram Offset 0x184bc3cc0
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
		File Offset 0x01D81F40
		Ram Offset 0x181d82b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tiles
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<T>>
			Default Value: 
	Method: TryAddData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D83080
		Ram Offset 0x181d83c80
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
		File Offset 0x01D83BC0
		Ram Offset 0x181d847c0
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
		File Offset 0x01D84440
		Ram Offset 0x181d85040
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
		File Offset 0x04BC5B50
		Ram Offset 0x184bc6750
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
		File Offset 0x04BC2E00
		Ram Offset 0x184bc3a00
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
		File Offset 0x01D813B0
		Ram Offset 0x181d81fb0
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
		File Offset 0x04BC57D0
		Ram Offset 0x184bc63d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelComponent
			Type: ProjectM.Tiles.TileModelComponent
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
