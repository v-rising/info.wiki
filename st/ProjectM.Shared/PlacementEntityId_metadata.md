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
		File Offset 0x01D3B1E0
		Ram Offset 0x181d3bde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityId
			Type: Unity.Entities.Entity
			Default Value: 
	Method: FromNewEntity:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
		File Offset 0x01D3B210
		Ram Offset 0x181d3be10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: createTileModelDataIndex
			Type: System.Int32
			Default Value: 
	Method: FromNewOrExistingEntity:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
		File Offset 0x01D3B290
		Ram Offset 0x181d3be90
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
		File Offset 0x01D3B140
		Ram Offset 0x181d3bd40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01D3B340
		Ram Offset 0x181d3bf40
		Virtual Method Slot: 3
