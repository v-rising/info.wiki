Type: ProjectM.NetherSpawnPositionMetadata:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.NetherSpawnPositionMetadata/SpawnPosition

	Static Field: MaxPositions
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Field: Pos0
		Type: ProjectM.NetherSpawnPositionMetadata/SpawnPosition
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Pos1
		Type: ProjectM.NetherSpawnPositionMetadata/SpawnPosition
		Offset in Defining Type: 0x54
		Has Default: False

	Field: Pos2
		Type: ProjectM.NetherSpawnPositionMetadata/SpawnPosition
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Pos3
		Type: ProjectM.NetherSpawnPositionMetadata/SpawnPosition
		Offset in Defining Type: 0xFC
		Has Default: False

	Method: get_Item:
		Accessibility: Public
		Return Type: ProjectM.NetherSpawnPositionMetadata/SpawnPosition
		File Offset 0x01D2FAD0
		Ram Offset 0x181d306d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2FC40
		Ram Offset 0x181d30840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: ProjectM.NetherSpawnPositionMetadata/SpawnPosition
			Default Value: 