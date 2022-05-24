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
		File Offset 0x027B9C80
		Ram Offset 0x1827bae80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: GetWall:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x027B9CB0
		Ram Offset 0x1827baeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: ProjectM.CastleBuilding.CardinalDirection
			Default Value: 
	Method: SetNeighbourFloor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B9CE0
		Ram Offset 0x1827baee0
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
		File Offset 0x027B9D10
		Ram Offset 0x1827baf10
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
		File Offset 0x027B9C00
		Ram Offset 0x1827bae00
		Virtual Method Slot: 65535

	Method: ClearWalls:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B9C40
		Ram Offset 0x1827bae40
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027B9D40
		Ram Offset 0x1827baf40
		Virtual Method Slot: 3
