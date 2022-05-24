Type: ProjectM.LineTraversalChunkContext`1:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: <ChunkBounds>k__BackingField
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CurrentChunkEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _TerrainChunks
		Type: ProjectM.Terrain.TerrainChunkLookup
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _BufferAccessor
		Type: Unity.Entities.BufferFromEntity`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CurrentChunkBuffer
		Type: Unity.Collections.NativeArray`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _HasBuffer
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_CurrentChunkEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: get_ChunkBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00D0EBC0
		Ram Offset 0x180d0fdc0
		Virtual Method Slot: 65535

	Method: set_ChunkBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0187ACD0
		Ram Offset 0x18187bed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D7CDF0
		Ram Offset 0x181d7dff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferAccessor
			Type: Unity.Entities.BufferFromEntity`1<T>
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
	Method: Step:
		Accessibility: Public
		Return Type: T
		File Offset 0x01D7C920
		Ram Offset 0x181d7db20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 