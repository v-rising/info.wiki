Type: ProjectM.Terrain.TerrainUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsValidBlockCoordinate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C800A0
		Ram Offset 0x181c80ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 
	Method: IsValidCornerCoordinate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C800B0
		Ram Offset 0x181c80cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 
	Method: IsValidTileCoordinate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C800C0
		Ram Offset 0x181c80cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 
	Method: GetCornerIndex:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01C80080
		Ram Offset 0x181c80c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 
	Method: GetTileIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C80090
		Ram Offset 0x181c80c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: GetTileIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD29C0
		Ram Offset 0x180bd35c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: xy
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: GetBlockIndex:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01C80070
		Ram Offset 0x181c80c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 