Type: ProjectM.TargetAoE:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: StartPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EndPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: MaxRange
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxRandomTimeAdded
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ThrowMaxHeightDiff
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ThrowArcHeight
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UseRandomOffset
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: RandomOffsetMin
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RandomOffsetRadius
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: MapCollisionRadius
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FindValidPositionFromMax
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Method: CalculateEndPosition:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x01C77190
		Ram Offset 0x181c77d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: aimData
			Type: ProjectM.EntityAimData
			Default Value: 
		Parameter 2:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 3:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 4:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
			Default Value: 
		Parameter 5:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 6:
			Name: rangeFactor
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: allowRandomOffset
			Type: System.Boolean
			Default Value: True