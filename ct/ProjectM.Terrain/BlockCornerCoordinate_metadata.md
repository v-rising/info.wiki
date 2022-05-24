Type: ProjectM.Terrain.BlockCornerCoordinate:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.BlockCornerCoordinate>

	Field: X
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Y
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E18990
		Ram Offset 0x180e19b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.UInt32
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01DBB200
		Ram Offset 0x181dbc400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1CC0
		Ram Offset 0x1832d2ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D01E80
		Ram Offset 0x181d03080
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1DC0
		Ram Offset 0x1832d2fc0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x032D1C30
		Ram Offset 0x1832d2e30
		Virtual Method Slot: 2

	Method: IsValidCoordinate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1E60
		Ram Offset 0x1832d3060
		Virtual Method Slot: 65535

	Method: GetIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x032D1E50
		Ram Offset 0x1832d3050
		Virtual Method Slot: 65535

	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainCoordinate
		File Offset 0x032D1E70
		Ram Offset 0x1832d3070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 