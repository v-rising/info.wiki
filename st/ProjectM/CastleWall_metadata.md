Type: ProjectM.CastleBuilding.CastleWall:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FloorNorth
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FloorEast
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FloorSouth
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: FloorWest
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Method: GetFloor:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x049AC110
		Ram Offset 0x1849acd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: SetFloor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AC140
		Ram Offset 0x1849acd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModel
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: ClearFloors:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AC0D0
		Ram Offset 0x1849accd0
		Virtual Method Slot: 65535
