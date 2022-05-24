Type: ProjectM.CastleBuilding.Placement.PlacementEntityId:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.CastleBuilding.Placement.PlacementEntityId>

	Field: ExistingEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CreateTileModelDataIndex
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x8
		Has Default: False

	Method: FromExistingEntity:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
		File Offset 0x038761F0
		Ram Offset 0x1838773f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityId
			Type: Unity.Entities.Entity
			Default Value: 
	Method: FromNewEntity:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
		File Offset 0x03876220
		Ram Offset 0x183877420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: createTileModelDataIndex
			Type: System.Int32
			Default Value: 
	Method: FromNewOrExistingEntity:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
		File Offset 0x038762A0
		Ram Offset 0x1838774a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: createTileModelDataIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entityId
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03876150
		Ram Offset 0x183877350
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03876350
		Ram Offset 0x183877550
		Virtual Method Slot: 3
