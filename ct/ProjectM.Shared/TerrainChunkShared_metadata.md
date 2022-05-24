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
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkCoordinate
			Type: Unity.Mathematics.int2
			Default Value: 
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

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03704120
		Ram Offset 0x183705320
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03703FD0
		Ram Offset 0x1837051d0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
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
			Type: ProjectM.Terrain.TerrainChunkShared
			Default Value: 
	Method: FromPosition:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunkShared
		File Offset 0x03704060
		Ram Offset 0x183705260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetRelativeTileCoordinate:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x03704230
		Ram Offset 0x183705430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float3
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
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x037043B0
		Ram Offset 0x1837055b0
		Virtual Method Slot: 3
