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
		File Offset 0x00E9E2E0
		Ram Offset 0x180e9eee0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111AED0
		Ram Offset 0x18111bad0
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
		File Offset 0x01802EB0
		Ram Offset 0x181803ab0
		Virtual Method Slot: 65535

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01802E90
		Ram Offset 0x181803a90
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802DE0
		Ram Offset 0x1818039e0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01802E40
		Ram Offset 0x181803a40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlockCornerConfiguration
			Default Value: 