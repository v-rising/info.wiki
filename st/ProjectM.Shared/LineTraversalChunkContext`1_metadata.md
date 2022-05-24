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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_ChunkBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x007047B0
		Ram Offset 0x1807053b0
		Virtual Method Slot: 65535

	Method: set_ChunkBounds:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00520D60
		Ram Offset 0x180521960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E34540
		Ram Offset 0x184e35140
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
		File Offset 0x04E34070
		Ram Offset 0x184e34c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 