Type: ProjectM.Tiles.TileModelLayerArrayInfo:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: LAYER_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Field: AbyssStart
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AbyssCount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: TerrainStart
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TerrainCount
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FloorStart
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: FloorCount
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PropStart
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PropCount
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: InitializeStartIndexes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C332C0
		Ram Offset 0x182c344c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityCount
			Type: System.Int32
			Default Value: 
	Method: AddAndReturnIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02C331F0
		Ram Offset 0x182c343f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: layer
			Type: ProjectM.Tiles.TileModelLayerEnum
			Default Value: 
	Method: SetCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C332E0
		Ram Offset 0x182c344e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: layer
			Type: ProjectM.Tiles.TileModelLayerEnum
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: SetStartIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C33310
		Ram Offset 0x182c34510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: layer
			Type: ProjectM.Tiles.TileModelLayerEnum
			Default Value: 
		Parameter 1:
			Name: startIndex
			Type: System.Int32
			Default Value: 
	Method: GetLayerStartAndCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C33260
		Ram Offset 0x182c34460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: layer
			Type: ProjectM.Tiles.TileModelLayerEnum
			Default Value: 
		Parameter 1:
			Name: start
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02C33340
		Ram Offset 0x182c34540
		Virtual Method Slot: 3
