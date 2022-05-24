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
		File Offset 0x02644740
		Ram Offset 0x182645940
		Virtual Method Slot: 65535

	Method: get_Center:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x027B2130
		Ram Offset 0x1827b3330
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B2100
		Ram Offset 0x1827b3300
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
		File Offset 0x01BCADD0
		Ram Offset 0x181bcbfd0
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
		File Offset 0x027B03F0
		Ram Offset 0x1827b15f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027B0480
		Ram Offset 0x1827b1680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Combine:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x027B0290
		Ram Offset 0x1827b1490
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
		File Offset 0x027B0A60
		Ram Offset 0x1827b1c60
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
		File Offset 0x027B03C0
		Ram Offset 0x1827b15c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: Intersects:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027B0B50
		Ram Offset 0x1827b1d50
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
		File Offset 0x027B0610
		Ram Offset 0x1827b1810
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027B0520
		Ram Offset 0x1827b1720
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027B0650
		Ram Offset 0x1827b1850
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027B0610
		Ram Offset 0x1827b1810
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
		File Offset 0x027B21B0
		Ram Offset 0x1827b33b0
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
		File Offset 0x027B09B0
		Ram Offset 0x1827b1bb0
		Virtual Method Slot: 65535

	Method: GetTotalTiles:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027B09E0
		Ram Offset 0x1827b1be0
		Virtual Method Slot: 65535

	Method: IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027B0BD0
		Ram Offset 0x1827b1dd0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027B1DC0
		Ram Offset 0x1827b2fc0
		Virtual Method Slot: 3

	Method: GetLocalTileFromLocalIndex:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x027B0900
		Ram Offset 0x1827b1b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localIndex
			Type: System.Int32
			Default Value: 
	Method: GetWorldTileFromLocalIndex:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x027B0A20
		Ram Offset 0x1827b1c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localIndex
			Type: System.Int32
			Default Value: 
	Method: GetLocalIndexFromLocalTile:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027B0720
		Ram Offset 0x1827b1920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: GetLocalIndexFromWorldTile:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027B0860
		Ram Offset 0x1827b1a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldTile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Offset:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x027B1790
		Ram Offset 0x1827b2990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileOffset
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: ToWorldSpaceAABB:
		Accessibility: Public
		Return Type: Unity.Mathematics.AABB
		File Offset 0x027B1E50
		Ram Offset 0x1827b3050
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
		File Offset 0x027B1CC0
		Ram Offset 0x1827b2ec0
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
		File Offset 0x027B1AB0
		Ram Offset 0x1827b2cb0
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
		File Offset 0x027B1ED0
		Ram Offset 0x1827b30d0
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
		File Offset 0x027B1D40
		Ram Offset 0x1827b2f40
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
		File Offset 0x027B1B80
		Ram Offset 0x1827b2d80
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
		File Offset 0x027B1980
		Ram Offset 0x1827b2b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: Rotate:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x027B17F0
		Ram Offset 0x1827b29f0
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
		File Offset 0x027B1F50
		Ram Offset 0x1827b3150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transformationMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
	Method: LogIfUnreasonable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B0BF0
		Ram Offset 0x1827b1df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: ProjectM.BoundsCheckSource
			Default Value: 
		Parameter 1:
			Name: guidHash
			Type: System.Int32
			Default Value: 0