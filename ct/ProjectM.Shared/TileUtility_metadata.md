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
		File Offset 0x027D7A80
		Ram Offset 0x1827d8c80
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
		File Offset 0x027D7B40
		Ram Offset 0x1827d8d40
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
		File Offset 0x027D7AE0
		Ram Offset 0x1827d8ce0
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
		File Offset 0x027D77C0
		Ram Offset 0x1827d89c0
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
		File Offset 0x027D6750
		Ram Offset 0x1827d7950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stepsRotated
			Type: System.Int32
			Default Value: 
	Method: GetTileRotationFromEulerY:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x027D74B0
		Ram Offset 0x1827d86b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eulerY
			Type: System.Single
			Default Value: 
	Method: nfmod:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x027D7DF0
		Ram Offset 0x1827d8ff0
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
		File Offset 0x027D6730
		Ram Offset 0x1827d7930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: TransformLocalBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x027D7D00
		Ram Offset 0x1827d8f00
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
		File Offset 0x027D7550
		Ram Offset 0x1827d8750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rot
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetAngleFromQuaternion:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x027D6530
		Ram Offset 0x1827d7730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rot
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: GetTileRotation:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x027D77F0
		Ram Offset 0x1827d89f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
	Method: GetAngleFromTileRotation:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x027D65E0
		Ram Offset 0x1827d77e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: GetNormalFromRotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x027D6780
		Ram Offset 0x1827d7980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: GetSnappedPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027D6D40
		Ram Offset 0x1827d7f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetSnappedPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x027D6DC0
		Ram Offset 0x1827d7fc0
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
		File Offset 0x027D6FE0
		Ram Offset 0x1827d81e0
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
		File Offset 0x027D6920
		Ram Offset 0x1827d7b20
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
		File Offset 0x027D6E40
		Ram Offset 0x1827d8040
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
		File Offset 0x027D6850
		Ram Offset 0x1827d7a50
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
		File Offset 0x027D6680
		Ram Offset 0x1827d7880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: heightOffset
			Type: ProjectM.PlacementHeightOffset
			Default Value: 
	Method: StandardSnap:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x027D7BC0
		Ram Offset 0x1827d8dc0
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
		File Offset 0x022E1790
		Ram Offset 0x1822e2990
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
		File Offset 0x027D7CD0
		Ram Offset 0x1827d8ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stepsRotated
			Type: System.Int32
			Default Value: 
	Method: AddTileRotation:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x027D6510
		Ram Offset 0x1827d7710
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
		File Offset 0x027D7C90
		Ram Offset 0x1827d8e90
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
		File Offset 0x027D7A10
		Ram Offset 0x1827d8c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: InsideMap:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027D79D0
		Ram Offset 0x1827d8bd0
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
		File Offset 0x027D7A40
		Ram Offset 0x1827d8c40
		Virtual Method Slot: 65535

	Method: BlockCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027D6520
		Ram Offset 0x1827d7720
		Virtual Method Slot: 65535

	Method: GetSourceTileRespectPivotRotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x027D7450
		Ram Offset 0x1827d8650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 