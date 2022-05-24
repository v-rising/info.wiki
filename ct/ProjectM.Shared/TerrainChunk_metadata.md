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
		File Offset 0x037062F0
		Ram Offset 0x1837074f0
		Virtual Method Slot: 65535

	Method: get_X:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D2CE80
		Ram Offset 0x180d2e080
		Virtual Method Slot: 65535

	Method: get_Y:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E18990
		Ram Offset 0x180e19b90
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
		File Offset 0x037062E0
		Ram Offset 0x1837074e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: xy
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: GetTileOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x037042B0
		Ram Offset 0x1837054b0
		Virtual Method Slot: 65535

	Method: GetBlockOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x03704090
		Ram Offset 0x183705290
		Virtual Method Slot: 65535

	Method: GetWorldOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x037042D0
		Ram Offset 0x1837054d0
		Virtual Method Slot: 65535

	Method: GetWorldCenter:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x03705B50
		Ram Offset 0x183706d50
		Virtual Method Slot: 65535

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03704120
		Ram Offset 0x183705320
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03704480
		Ram Offset 0x183705680
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: IsWithinWorldLimit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037060E0
		Ram Offset 0x1837072e0
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D01E80
		Ram Offset 0x181d03080
		Virtual Method Slot: 5

		Parameter 0:
			Name: other
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D01E80
		Ram Offset 0x181d03080
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: FromPosition:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x03704510
		Ram Offset 0x183705710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: FromPosition:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x03704630
		Ram Offset 0x183705830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: FromWorldTile:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x03704740
		Ram Offset 0x183705940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x037059D0
		Ram Offset 0x183706bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x03705AE0
		Ram Offset 0x183706ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x03705A40
		Ram Offset 0x183706c40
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
		File Offset 0x03704180
		Ram Offset 0x183705380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x037040B0
		Ram Offset 0x1837052b0
		Virtual Method Slot: 65535

	Method: GetAABB:
		Accessibility: Public
		Return Type: Unity.Mathematics.AABB
		File Offset 0x03704850
		Ram Offset 0x183705a50
		Virtual Method Slot: 65535

	Method: ToShared:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunkShared
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 65535

	Method: GetIntersectingChunks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037048F0
		Ram Offset 0x183705af0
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
		File Offset 0x03705140
		Ram Offset 0x183706340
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
		File Offset 0x0230E0C0
		Ram Offset 0x18230f2c0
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
		File Offset 0x03704310
		Ram Offset 0x183705510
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
		File Offset 0x03705BA0
		Ram Offset 0x183706da0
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
		File Offset 0x03706150
		Ram Offset 0x183707350
		Virtual Method Slot: 3

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01DBB200
		Ram Offset 0x181dbc400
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
		File Offset 0x032D1CC0
		Ram Offset 0x1832d2ec0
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
		File Offset 0x037061E0
		Ram Offset 0x1837073e0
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
		File Offset 0x03704440
		Ram Offset 0x183705640
		Virtual Method Slot: 6

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 