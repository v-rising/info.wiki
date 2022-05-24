Type: ProjectM.BakeStaticTileDataSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_0
		ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_1
		ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_2
		ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_3
		ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_4
		ProjectM.BakeStaticTileDataSystem/<>c__DisplayClass7_5
		ProjectM.BakeStaticTileDataSystem/<>c
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4

	Field: _TileCollisionQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LineOfSightQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PlacementQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PathfindingQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SurfaceFluffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _TerrainQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BDA7E0
		Ram Offset 0x181bdb3e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BDA8D0
		Ram Offset 0x181bdb4d0
		Virtual Method Slot: 13

	Method: ProcessPaintedCollisionTiles:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BDD130
		Ram Offset 0x181bddd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunk
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: blobCache
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.CollisionData>>>
			Default Value: 
		Parameter 2:
			Name: bounds
			Type: Unity.Collections.NativeList`1<ProjectM.BoundsMinMax>
			Default Value: 
		Parameter 3:
			Name: bakedData
			Type: Unity.Collections.NativeList`1<ProjectM.Tiles.BakedCollisionTiles>
			Default Value: 
		Parameter 4:
			Name: sortDatas
			Type: Unity.Collections.NativeList`1<ProjectM.SortData>
			Default Value: 
	Method: GetOrCacheTileDatas:
		Accessibility: Private
		Return Type: Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>>
		File Offset 0x00772050
		Ram Offset 0x180772c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: System.Nullable`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 1:
			Name: tileDataBlobCache
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>>>
			Default Value: 
		Parameter 2:
			Name: tileDatas
			Type: ProjectM.Tiles.TileDatas`1<T>
			Default Value: 
	Method: GetOrCacheTileDatas:
		Accessibility: Private
		Return Type: Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>>
		File Offset 0x007720C0
		Ram Offset 0x180772cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: System.Nullable`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 1:
			Name: tileDataBlobCache
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>>>
			Default Value: 
		Parameter 2:
			Name: tileDatasPtr
			Type: System.Void*
			Default Value: 
		Parameter 3:
			Name: tileDataLength
			Type: System.Int32
			Default Value: 
	Method: GetOrCacheTileDatas2dArray:
		Accessibility: Private
		Return Type: Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>>
		File Offset 0x00771BD0
		Ram Offset 0x1807727d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: System.Nullable`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 1:
			Name: tileDataBlobCache
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>>>
			Default Value: 
		Parameter 2:
			Name: tileDatas
			Type: ProjectM.Tiles.TileDatas2dArray`1<T>
			Default Value: 
	Method: GetOrCacheTileDatas2dArray:
		Accessibility: Private
		Return Type: Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>>
		File Offset 0x00771CA0
		Ram Offset 0x1807728a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: System.Nullable`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 1:
			Name: tileDataBlobCache
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>>>
			Default Value: 
		Parameter 2:
			Name: localBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: tileDatasPtr
			Type: System.Void*
			Default Value: 
		Parameter 4:
			Name: tileDatasExistsPtr
			Type: System.Void*
			Default Value: 
		Parameter 5:
			Name: tileDataLength
			Type: System.Int32
			Default Value: 
	Method: BakeBounds:
		Accessibility: Private
		Return Type: Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.BakedBoundsBlob>
		File Offset 0x01BD9F60
		Ram Offset 0x181bdab60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sortDatas
			Type: Unity.Collections.NativeArray`1<ProjectM.SortData>
			Default Value: 
		Parameter 1:
			Name: bounds
			Type: Unity.Collections.NativeArray`1<ProjectM.BoundsMinMax>
			Default Value: 
	Method: SaveLayerInArray:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BDD5B0
		Ram Offset 0x181bde1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: layer
			Type: ProjectM.Tiles.TileModelLayerEnum
			Default Value: 
		Parameter 1:
			Name: start
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: data
			Type: ProjectM.Tiles.TileModelLayerArrayInfo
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
		File Offset 0x01BDA360
		Ram Offset 0x181bdaf60
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BDD5F0
		Ram Offset 0x181bde1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BDD800
		Ram Offset 0x181bde400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BDDA10
		Ram Offset 0x181bde610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BDDC80
		Ram Offset 0x181bde880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01BDDE90
		Ram Offset 0x181bdea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000029$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BDA1D0
		Ram Offset 0x181bdadd0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000032$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BDA220
		Ram Offset 0x181bdae20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_0000003B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BDA270
		Ram Offset 0x181bdae70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_00000044$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BDA2C0
		Ram Offset 0x181bdaec0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob4_RunWithoutJobSystem_0000004D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BDA310
		Ram Offset 0x181bdaf10
		Virtual Method Slot: 65535
