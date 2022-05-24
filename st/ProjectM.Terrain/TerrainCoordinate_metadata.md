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
		File Offset 0x0111AED0
		Ram Offset 0x18111bad0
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
		File Offset 0x0111AD20
		Ram Offset 0x18111b920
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
		File Offset 0x0111AEE0
		Ram Offset 0x18111bae0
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
		File Offset 0x0111AD20
		Ram Offset 0x18111b920
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.TerrainCoordinate
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0111AC70
		Ram Offset 0x18111b870
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0111AD60
		Ram Offset 0x18111b960
		Virtual Method Slot: 2

	Method: IsValidCoordinate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0111AE40
		Ram Offset 0x18111ba40
		Virtual Method Slot: 65535

	Method: GetIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0111ADB0
		Ram Offset 0x18111b9b0
		Virtual Method Slot: 65535
