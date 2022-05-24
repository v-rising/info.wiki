Type: ProjectM.BoundsMinMax:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.BoundsMinMax>

	Field: Min
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Max
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00E0A610
		Ram Offset 0x180e0b210
		Virtual Method Slot: 65535

	Method: get_Center:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00FB5910
		Ram Offset 0x180fb6510
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB58D0
		Ram Offset 0x180fb64d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minX
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: minY
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxX
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: maxY
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB5900
		Ram Offset 0x180fb6500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: max
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB3BC0
		Ram Offset 0x180fb47c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB3C50
		Ram Offset 0x180fb4850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Combine:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FB3A60
		Ram Offset 0x180fb4660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds1
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: bounds2
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: Intersection:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FB4230
		Ram Offset 0x180fb4e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds1
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: bounds2
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB3B90
		Ram Offset 0x180fb4790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: Intersects:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB4320
		Ram Offset 0x180fb4f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds1
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: bounds2
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB3DE0
		Ram Offset 0x180fb49e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB3CF0
		Ram Offset 0x180fb48f0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FB3E20
		Ram Offset 0x180fb4a20
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB3DE0
		Ram Offset 0x180fb49e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB5990
		Ram Offset 0x180fb6590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: GetSize:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00FB4180
		Ram Offset 0x180fb4d80
		Virtual Method Slot: 65535

	Method: GetTotalTiles:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FB41B0
		Ram Offset 0x180fb4db0
		Virtual Method Slot: 65535

	Method: IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB43A0
		Ram Offset 0x180fb4fa0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FB5590
		Ram Offset 0x180fb6190
		Virtual Method Slot: 3

	Method: GetLocalTileFromLocalIndex:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00FB40D0
		Ram Offset 0x180fb4cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localIndex
			Type: System.Int32
			Default Value: 
	Method: GetWorldTileFromLocalIndex:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00FB41F0
		Ram Offset 0x180fb4df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localIndex
			Type: System.Int32
			Default Value: 
	Method: GetLocalIndexFromLocalTile:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FB3EF0
		Ram Offset 0x180fb4af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: GetLocalIndexFromWorldTile:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FB4030
		Ram Offset 0x180fb4c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Offset:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FB4F60
		Ram Offset 0x180fb5b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileOffset
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: ToWorldSpaceAABB:
		Accessibility: Public
		Return Type: Unity.Mathematics.AABB
		File Offset 0x00FB5620
		Ram Offset 0x180fb6220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: yCenter
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: yHeight
			Type: System.Single
			Default Value: 
	Method: ToLocalSpaceAABB:
		Accessibility: Public
		Return Type: Unity.Mathematics.AABB
		File Offset 0x00FB5490
		Ram Offset 0x180fb6090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: yCenter
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: yHeight
			Type: System.Single
			Default Value: 
	Method: ToAABB:
		Accessibility: Private
		Return Type: Unity.Mathematics.AABB
		File Offset 0x00FB5280
		Ram Offset 0x180fb5e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: yCenter
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: yHeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: ToWorldSpaceBounds:
		Accessibility: Public
		Return Type: UnityEngine.Bounds
		File Offset 0x00FB56A0
		Ram Offset 0x180fb62a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: yCenter
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: yHeight
			Type: System.Single
			Default Value: 
	Method: ToLocalSpaceBounds:
		Accessibility: Public
		Return Type: UnityEngine.Bounds
		File Offset 0x00FB5510
		Ram Offset 0x180fb6110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: yCenter
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: yHeight
			Type: System.Single
			Default Value: 
	Method: ToBounds:
		Accessibility: Private
		Return Type: UnityEngine.Bounds
		File Offset 0x00FB5350
		Ram Offset 0x180fb5f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: yCenter
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: yHeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: Rotate:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FB5150
		Ram Offset 0x180fb5d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: Rotate:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FB4FC0
		Ram Offset 0x180fb5bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 1:
			Name: tilePivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: Transform:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FB5720
		Ram Offset 0x180fb6320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transformationMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
	Method: LogIfUnreasonable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB43C0
		Ram Offset 0x180fb4fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: ProjectM.BoundsCheckSource
			Default Value: 
		Parameter 1:
			Name: guidHash
			Type: System.Int32
			Default Value: 0