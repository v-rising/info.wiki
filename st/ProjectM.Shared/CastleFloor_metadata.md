Type: ProjectM.CastleBuilding.CastleFloor:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FloorType
		Type: ProjectM.CastleBuilding.CastleFloorTypes
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RoofType
		Type: ProjectM.Roofs.RoofCategoryType
		Offset in Defining Type: 0x4
		Has Default: False

	Field: NeighbourFloorNorth
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NeighbourFloorEast
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: NeighbourFloorSouth
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: NeighbourFloorWest
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: WallNorth
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x28
		Has Default: False

	Field: WallEast
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: WallSouth
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x38
		Has Default: False

	Field: WallWest
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x40
		Has Default: False

	Method: GetNeighbourFloor:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00FBD470
		Ram Offset 0x180fbe070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: GetWall:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00FBD4A0
		Ram Offset 0x180fbe0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: SetNeighbourFloor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FBD4D0
		Ram Offset 0x180fbe0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModel
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: SetWall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FBD500
		Ram Offset 0x180fbe100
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
		File Offset 0x00FBD3F0
		Ram Offset 0x180fbdff0
		Virtual Method Slot: 65535

	Method: ClearWalls:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FBD430
		Ram Offset 0x180fbe030
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FBD530
		Ram Offset 0x180fbe130
		Virtual Method Slot: 3
