Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetParentTerrainJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetTerrainChunkJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetChunkSceneIdJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetWorldRenderBoundsJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetLocalToWorldJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetTranslationJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetChunkWorldRenderBoundsJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticNetworkedLookupJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticTransformIndexJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetSurfaceFluffJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetBatchedSurfaceFluffJob
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetSurfaceFluffSegmentGroup
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetBatchedFluffSegmentData
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_SurfaceControlColors
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_SurfaceControlIndexes
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_ChunkBaseGameplayHeights
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_ChunkBaseTerrainHeights
		ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_ControllableAreas

	Field: _TerrainChunkQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ChunkSceneIdQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ParentTerrainQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _OffsetWorldRenderBoundsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _OffsetChunkWorldRenderBoundsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _OffsetLocalToWorldQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _OffsetTranslationQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _OffsetSurfaceFluffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _OffsetSurfaceFluffSegmentGroupQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _OffsetBatchedFluffSegmentDataQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _OffsetBatchedSurfaceFluffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _RotateSurfaceControlColorsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _RotateSurfaceControlIndexesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _RotateSurfaceTypeQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _RotateBaseTerrainHeightsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _RotateBaseGameplayHeightsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _RotateControllableAreasQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _StaticTransformIndexQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _MakeStaticQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _SingletonEntityQuery_ProcessChunkTask_1
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x148
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110A2D0
		Ram Offset 0x18110aed0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110B830
		Ram Offset 0x18110c430
		Virtual Method Slot: 13

	Method: CreateDirtyEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01109660
		Ram Offset 0x18110a260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: moveChunkTask
			Type: ProjectM.Terrain.ProcessChunkTask
			Default Value: 
	Method: SetParentTerrain:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0110C6C0
		Ram Offset 0x18110d2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: moveChunkTask
			Type: ProjectM.Terrain.ProcessChunkTask
			Default Value: 
		Parameter 1:
			Name: allInputDeps
			Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
			Default Value: 
	Method: SetTerrainChunk:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0110C7F0
		Ram Offset 0x18110d3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: moveChunkTask
			Type: ProjectM.Terrain.ProcessChunkTask
			Default Value: 
		Parameter 1:
			Name: allInputDeps
			Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
			Default Value: 
	Method: OffsetStandardTranslationComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01109C10
		Ram Offset 0x18110a810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: moveChunkTask
			Type: ProjectM.Terrain.ProcessChunkTask
			Default Value: 
		Parameter 1:
			Name: allInputDeps
			Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
			Default Value: 
	Method: OffsetStaticNetworkedLookup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01109FF0
		Ram Offset 0x18110abf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: moveChunkTask
			Type: ProjectM.Terrain.ProcessChunkTask
			Default Value: 
		Parameter 1:
			Name: allInputDeps
			Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
			Default Value: 
	Method: OffsetFluffWithSyncPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011097C0
		Ram Offset 0x18110a3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: moveChunkTask
			Type: ProjectM.Terrain.ProcessChunkTask
			Default Value: 
		Parameter 1:
			Name: allInputDeps
			Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
			Default Value: 
	Method: RotateLocalChunkTile:
		Accessibility: Private
		Return Type: Unity.Mathematics.int2
		File Offset 0x0110C650
		Ram Offset 0x18110d250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkTile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 2:
			Name: rotateAroundTileCenter
			Type: System.Boolean
			Default Value: False
	Method: RotateLocalChunkBounds:
		Accessibility: Private
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x0110C500
		Ram Offset 0x18110d100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: RotateChunkBuffers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0110C0D0
		Ram Offset 0x18110ccd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: moveChunkTask
			Type: ProjectM.Terrain.ProcessChunkTask
			Default Value: 
		Parameter 1:
			Name: allInputDeps
			Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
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
		File Offset 0x0110A220
		Ram Offset 0x18110ae20
		Virtual Method Slot: 4
