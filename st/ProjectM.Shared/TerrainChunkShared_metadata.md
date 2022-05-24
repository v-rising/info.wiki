Type: ProjectM.Terrain.TerrainChunkShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.ISharedComponentData
		System.IEquatable`1<ProjectM.Terrain.TerrainChunkShared>
		System.IEquatable`1<Unity.Mathematics.int2>

	Field: Chunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_X:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: get_Y:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkCoordinate
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0108CB30
		Ram Offset 0x18108d730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: GetTileOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01C7B0C0
		Ram Offset 0x181c7bcc0
		Virtual Method Slot: 65535

	Method: GetBlockOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01C7AEA0
		Ram Offset 0x181c7baa0
		Virtual Method Slot: 65535

	Method: GetWorldOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x01C7B0E0
		Ram Offset 0x181c7bce0
		Virtual Method Slot: 65535

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C7AF30
		Ram Offset 0x181c7bb30
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7ADE0
		Ram Offset 0x181c7b9e0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802CF0
		Ram Offset 0x1818038f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: other
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802CF0
		Ram Offset 0x1818038f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.TerrainChunkShared
			Default Value: 
	Method: FromPosition:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunkShared
		File Offset 0x01C7AE70
		Ram Offset 0x181c7ba70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01C7B040
		Ram Offset 0x181c7bc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetLocalTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01C7AF90
		Ram Offset 0x181c7bb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x01C7AEC0
		Ram Offset 0x181c7bac0
		Virtual Method Slot: 65535

	Method: GetWorldTransformMatrix:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x01C7B120
		Ram Offset 0x181c7bd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 1:
			Name: includeWorldOffset
			Type: System.Boolean
			Default Value: True
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01C7B1C0
		Ram Offset 0x181c7bdc0
		Virtual Method Slot: 3
