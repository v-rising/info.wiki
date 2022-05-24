Type: ProjectM.Tiles.TileUtility:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: TOTAL_ROTATION_STEPS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Method: RotateTilePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDB2F0
		Ram Offset 0x180fdbef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 3:
			Name: rotateAroundTileCenter
			Type: System.Boolean
			Default Value: 
	Method: RotateTilePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FDB3B0
		Ram Offset 0x180fdbfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 3:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: RotateTilePosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00FDB350
		Ram Offset 0x180fdbf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: GetTileRotationOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00FDB010
		Ram Offset 0x180fdbc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: GetEulerRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FD9FA0
		Ram Offset 0x180fdaba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stepsRotated
			Type: System.Int32
			Default Value: 
	Method: GetTileRotationFromEulerY:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x00FDAD00
		Ram Offset 0x180fdb900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eulerY
			Type: System.Single
			Default Value: 
	Method: nfmod:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00FDB660
		Ram Offset 0x180fdc260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: b
			Type: System.Single
			Default Value: 
	Method: GetEulerRotationFromTileRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FD9F80
		Ram Offset 0x180fdab80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: TransformLocalBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FDB570
		Ram Offset 0x180fdc170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 2:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 3:
			Name: localBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: GetTileRotationFromQuaternion:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x00FDADA0
		Ram Offset 0x180fdb9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rot
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetAngleFromQuaternion:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FD9D80
		Ram Offset 0x180fda980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rot
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetTileRotation:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x00FDB040
		Ram Offset 0x180fdbc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
	Method: GetAngleFromTileRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FD9E30
		Ram Offset 0x180fdaa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: GetNormalFromRotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00FD9FD0
		Ram Offset 0x180fdabd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: GetSnappedPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FDA590
		Ram Offset 0x180fdb190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetSnappedPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FDA610
		Ram Offset 0x180fdb210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: GetSnappedPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FDA830
		Ram Offset 0x180fdb430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 3:
			Name: tileRotation
			Type: System.Single
			Default Value: 
	Method: GetSnappedPositionWithHeight:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FDA170
		Ram Offset 0x180fdad70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 3:
			Name: tileRotation
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: heightPickingConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
		Parameter 5:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
	Method: GetSnappedPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FDA690
		Ram Offset 0x180fdb290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: tileModel
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: autoSnapToGrid
			Type: System.Boolean
			Default Value: 
	Method: GetPositionWithHeight:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FDA0A0
		Ram Offset 0x180fdaca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: collisionFilterFlags
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
	Method: GetBuildingHeightOffset:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FD9ED0
		Ram Offset 0x180fdaad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: heightOffset
			Type: ProjectM.PlacementHeightOffset
			Default Value: 
	Method: StandardSnap:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x00FDB430
		Ram Offset 0x180fdc030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: xz
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: snapOffset
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: snapSize
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: Mod:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00FDB2D0
		Ram Offset 0x180fdbed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: m
			Type: System.Int32
			Default Value: 
	Method: TileRotationFromInt:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x00FDB540
		Ram Offset 0x180fdc140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stepsRotated
			Type: System.Int32
			Default Value: 
	Method: AddTileRotation:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x00FD9D60
		Ram Offset 0x180fda960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceTileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 1:
			Name: tileRotationToAdd
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: SubtractTileRotation:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x00FDB500
		Ram Offset 0x180fdc100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceTileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 1:
			Name: tileRotationToSubtract
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: InsideMap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FDB260
		Ram Offset 0x180fdbe60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: InsideMap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FDB220
		Ram Offset 0x180fdbe20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: MapBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x00FDB290
		Ram Offset 0x180fdbe90
		Virtual Method Slot: 65535

	Method: BlockCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FD9D70
		Ram Offset 0x180fda970
		Virtual Method Slot: 65535

	Method: GetSourceTileRespectPivotRotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00FDACA0
		Ram Offset 0x180fdb8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 