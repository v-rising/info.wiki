Type: ProjectM.Pathfinding.TerrainData:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Pathfinding.TerrainData>

	Nested Types:
		ProjectM.Pathfinding.TerrainData/<TerrainTypes>e__FixedBuffer

	Field: TerrainTypes
		Type: ProjectM.Pathfinding.TerrainData/<TerrainTypes>e__FixedBuffer
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _B0
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _B1
		Type: System.Byte
		Offset in Defining Type: 0x1
		Has Default: False

	Field: _B2
		Type: System.Byte
		Offset in Defining Type: 0x2
		Has Default: False

	Field: _B3
		Type: System.Byte
		Offset in Defining Type: 0x3
		Has Default: False

	Field: _B4
		Type: System.Byte
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7D2F0
		Ram Offset 0x181c7def0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainType
			Type: ProjectM.Pathfinding.TerrainType
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x01C7D220
		Ram Offset 0x181c7de20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainType
			Type: ProjectM.Pathfinding.TerrainType
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7D1C0
		Ram Offset 0x181c7ddc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
	Method: Increment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7D250
		Ram Offset 0x181c7de50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainType
			Type: ProjectM.Pathfinding.TerrainType
			Default Value: 
	Method: Increase:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7D230
		Ram Offset 0x181c7de30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainType
			Type: ProjectM.Pathfinding.TerrainType
			Default Value: 
		Parameter 1:
			Name: amount
			Type: System.Byte
			Default Value: 
	Method: Decrease:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7D1A0
		Ram Offset 0x181c7dda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainType
			Type: ProjectM.Pathfinding.TerrainType
			Default Value: 
		Parameter 1:
			Name: amount
			Type: System.Byte
			Default Value: 
	Method: Reduce:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01C7D270
		Ram Offset 0x181c7de70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: agent
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 1:
			Name: tile
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
	Method: op_Addition:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.TerrainData
		File Offset 0x01C7D300
		Ram Offset 0x181c7df00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 