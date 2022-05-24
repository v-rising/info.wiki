Type: ProjectM.Terrain.BlockCornerConfiguration:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.BlockCornerConfiguration>

	Field: BlockType
		Type: ProjectM.Terrain.BlockType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SubType
		Type: ProjectM.Terrain.BlockGroup
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Level
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Invalid:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlockCornerConfiguration
		File Offset 0x027D5990
		Ram Offset 0x1827d6b90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129D290
		Ram Offset 0x18129e490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockType
			Type: ProjectM.Terrain.BlockType
			Default Value: 
		Parameter 1:
			Name: specificBlockGroup
			Type: ProjectM.Terrain.BlockGroup
			Default Value: 
		Parameter 2:
			Name: level
			Type: System.Int32
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1DB0
		Ram Offset 0x1832d2fb0
		Virtual Method Slot: 65535

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x032D1D90
		Ram Offset 0x1832d2f90
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1CE0
		Ram Offset 0x1832d2ee0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1D40
		Ram Offset 0x1832d2f40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlockCornerConfiguration
			Default Value: 