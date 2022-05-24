Type: ProjectM.Terrain.UpdateSurfaceTextureSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.UpdateSurfaceTextureSystem/FindChunksInCameraJob

	Field: _FrameCount
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RecalculateQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CameraUserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TerrainChunkQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ChunksInCamera
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _CullingPlanes
		Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float4>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SurfaceTextureManager
		Type: ProjectM.Terrain.SurfaceTextureManager
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111D630
		Ram Offset 0x18111e230
		Virtual Method Slot: 5

	Method: UpdateTextureManager:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0111E700
		Ram Offset 0x18111f300
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111D920
		Ram Offset 0x18111e520
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111D9F0
		Ram Offset 0x18111e5f0
		Virtual Method Slot: 13

	Method: UpdateChunkTexture:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0111DFC0
		Ram Offset 0x18111ebc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surfaceTextureManager
			Type: ProjectM.Terrain.SurfaceTextureManager
			Default Value: 
		Parameter 1:
			Name: chunkLookup
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 2:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 3:
			Name: updateControlAndIndexMap
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: updateHeights
			Type: System.Boolean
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
