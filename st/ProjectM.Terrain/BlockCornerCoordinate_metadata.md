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
		File Offset 0x0108CB30
		Ram Offset 0x18108d730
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
		File Offset 0x01802D60
		Ram Offset 0x181803960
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
		File Offset 0x01802DC0
		Ram Offset 0x1818039c0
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
		File Offset 0x01802CF0
		Ram Offset 0x1818038f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802EC0
		Ram Offset 0x181803ac0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01802D10
		Ram Offset 0x181803910
		Virtual Method Slot: 2

	Method: IsValidCoordinate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802F60
		Ram Offset 0x181803b60
		Virtual Method Slot: 65535

	Method: GetIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01802F50
		Ram Offset 0x181803b50
		Virtual Method Slot: 65535

	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainCoordinate
		File Offset 0x01802F70
		Ram Offset 0x181803b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.Terrain.BlockCornerCoordinate
			Default Value: 