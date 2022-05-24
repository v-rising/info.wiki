Type: ProjectM.PlacementData:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Tiles.ITileData

	Field: Types
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Requirements
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Restrictions
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Replaces
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x60
		Has Default: False

	Field: AttachesTo
		Type: ProjectM.Tiles.PlacementTypeData
		Offset in Defining Type: 0x80
		Has Default: False

	Method: CheckAll:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D3A7C0
		Ram Offset 0x181d3b3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementData
			Type: ProjectM.PlacementData
			Default Value: 
	Method: Merge:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3AAA0
		Ram Offset 0x181d3b6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.PlacementData
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01D3AE10
		Ram Offset 0x181d3ba10
		Virtual Method Slot: 3
