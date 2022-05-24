Type: ProjectM.TravelBuff:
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

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HeightCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Height
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RotationMode
		Type: ProjectM.MovementCurveRotationMode
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: CurveId
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaxHeightDiff
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ExtraDistanceAllowed
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DenyLowerHeight
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: StopAtHighCollision
		Type: System.Boolean
		Offset in Defining Type: 0x3D
		Has Default: False

	Method: GetTargetPositionFromInput:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FDD330
		Ram Offset 0x180fddf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aimPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: travelBuffSpawn
			Type: ProjectM.TravelBuffSpawn
			Default Value: 
		Parameter 2:
			Name: startPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 4:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 5:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 6:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
			Default Value: 
		Parameter 7:
			Name: maxHeightDiff
			Type: System.Single
			Default Value: 6
		Parameter 8:
			Name: extraDistanceAllowed
			Type: System.Single
			Default Value: 0
		Parameter 9:
			Name: stopAtHighCollision
			Type: System.Boolean
			Default Value: False
		Parameter 10:
			Name: denyLowerHeight
			Type: System.Boolean
			Default Value: False