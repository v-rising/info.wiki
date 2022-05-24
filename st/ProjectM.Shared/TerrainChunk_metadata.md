Type: ProjectM.Terrain.TerrainChunk:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.Terrain.TerrainChunk>
		System.IEquatable`1<Unity.Mathematics.int2>
		System.IComparable`1<ProjectM.Terrain.TerrainChunk>

	Nested Types:
		ProjectM.Terrain.TerrainChunk/Intersection

	Field: ChunkCoordinate
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_MiddleOfTheWorld:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x01C7D100
		Ram Offset 0x181c7dd00
		Virtual Method Slot: 65535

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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7D0F0
		Ram Offset 0x181c7dcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: xy
			Type: Unity.Mathematics.int2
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

	Method: GetWorldCenter:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x01C7C960
		Ram Offset 0x181c7d560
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
		File Offset 0x01C7B290
		Ram Offset 0x181c7be90
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: IsWithinWorldLimit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7CEF0
		Ram Offset 0x181c7daf0
		Virtual Method Slot: 65535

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
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: FromPosition:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x01C7B320
		Ram Offset 0x181c7bf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: FromPosition:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x01C7B440
		Ram Offset 0x181c7c040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: FromWorldTile:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x01C7B550
		Ram Offset 0x181c7c150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01C7C7E0
		Ram Offset 0x181c7d3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01C7C8F0
		Ram Offset 0x181c7d4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x01C7C850
		Ram Offset 0x181c7d450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: insideChunk
			Type: System.Boolean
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

	Method: GetAABB:
		Accessibility: Public
		Return Type: Unity.Mathematics.AABB
		File Offset 0x01C7B660
		Ram Offset 0x181c7c260
		Virtual Method Slot: 65535

	Method: ToShared:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunkShared
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 65535

	Method: GetIntersectingChunks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7B700
		Ram Offset 0x181c7c300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: intersections
			Type: Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk/Intersection>
			Default Value: 
	Method: GetIntersectingChunks:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection>
		File Offset 0x01C7BF50
		Ram Offset 0x181c7cb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetChunkTilesWithinWorldBounds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004F0180
		Ram Offset 0x1804f0d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 1:
			Name: getTiles
			Type: Unity.Entities.BufferFromEntity`1<T>
			Default Value: 
		Parameter 2:
			Name: worldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: invalidDefaultValue
			Type: T
			Default Value: 
		Parameter 4:
			Name: result
			Type: Unity.Collections.NativeArray`1<T>
			Default Value: 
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
	Method: GetWorldTransformMatrix:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x01C7C9B0
		Ram Offset 0x181c7d5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 1:
			Name: additionalWorldOffset
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01C7CF60
		Ram Offset 0x181c7db60
		Virtual Method Slot: 3

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802D60
		Ram Offset 0x181803960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802DC0
		Ram Offset 0x1818039c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: TryParse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7CFF0
		Ram Offset 0x181c7dbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C7B250
		Ram Offset 0x181c7be50
		Virtual Method Slot: 6

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 