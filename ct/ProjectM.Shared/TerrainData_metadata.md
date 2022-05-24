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
		File Offset 0x037064E0
		Ram Offset 0x1837076e0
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
		File Offset 0x03706410
		Ram Offset 0x183707610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainType
			Type: ProjectM.Pathfinding.TerrainType
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037063B0
		Ram Offset 0x1837075b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
	Method: Increment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03706440
		Ram Offset 0x183707640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainType
			Type: ProjectM.Pathfinding.TerrainType
			Default Value: 
	Method: Increase:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03706420
		Ram Offset 0x183707620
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
		File Offset 0x03706390
		Ram Offset 0x183707590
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
		File Offset 0x03706460
		Ram Offset 0x183707660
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
		File Offset 0x037064F0
		Ram Offset 0x1837076f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 