Type: ProjectM.Terrain.TerrainCoordinate:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.TerrainCoordinate>

	Field: CoordinateSystem
		Type: ProjectM.Terrain.TerrainCoordinateSystem
		Offset in Defining Type: 0x0
		Has Default: False

	Field: X
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Y
		Type: System.UInt32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129D290
		Ram Offset 0x18129e490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinateSystem
			Type: ProjectM.Terrain.TerrainCoordinateSystem
			Default Value: 
		Parameter 1:
			Name: x
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: y
			Type: System.UInt32
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A2C1C0
		Ram Offset 0x182a2d3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A2C370
		Ram Offset 0x182a2d570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A2C1C0
		Ram Offset 0x182a2d3c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A2C110
		Ram Offset 0x182a2d310
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02A2C200
		Ram Offset 0x182a2d400
		Virtual Method Slot: 2

	Method: IsValidCoordinate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A2C2E0
		Ram Offset 0x182a2d4e0
		Virtual Method Slot: 65535

	Method: GetIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02A2C250
		Ram Offset 0x182a2d450
		Virtual Method Slot: 65535
