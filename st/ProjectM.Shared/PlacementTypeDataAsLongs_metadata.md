Type: ProjectM.Tiles.PlacementTypeDataAsLongs:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: BasicFlags
		Type: System.Int64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ObjectFlags
		Type: System.Byte
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TerrainFlags
		Type: System.Byte
		Offset in Defining Type: 0x9
		Has Default: False

	Field: FloorFlags
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: UnitFlags
		Type: System.Byte
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WallFlags
		Type: System.Byte
		Offset in Defining Type: 0x19
		Has Default: False

	Field: EntranceFlags
		Type: System.Byte
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: LiquidFlags
		Type: System.Byte
		Offset in Defining Type: 0x1B
		Has Default: False

	Field: MustMatchAll
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Tiles.PlacementTypeData
		File Offset 0x01D3B5E0
		Ram Offset 0x181d3c1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementTypes
			Type: ProjectM.Tiles.PlacementTypeDataAsLongs
			Default Value: 