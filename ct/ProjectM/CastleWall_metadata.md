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
		File Offset 0x023DC740
		Ram Offset 0x1823dd940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: SetFloor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DC770
		Ram Offset 0x1823dd970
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
		File Offset 0x023DC700
		Ram Offset 0x1823dd900
		Virtual Method Slot: 65535
