Type: ProjectM.Terrain.BlocksetTileWithLevel:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.BlocksetTileWithLevel>
		System.IComparable`1<ProjectM.Terrain.BlocksetTileWithLevel>

	Field: TileType
		Type: ProjectM.Terrain.BlocksetTileType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Level
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Invalid:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlocksetTileWithLevel
		File Offset 0x00E0A610
		Ram Offset 0x180e0b210
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01805DA0
		Ram Offset 0x1818069a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileType
			Type: ProjectM.Terrain.BlocksetTileType
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Int32
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01805AC0
		Ram Offset 0x1818066c0
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018057F0
		Ram Offset 0x1818063f0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018056C0
		Ram Offset 0x1818062c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlocksetTileWithLevel
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01805BA0
		Ram Offset 0x1818067a0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01805CB0
		Ram Offset 0x1818068b0
		Virtual Method Slot: 3

	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01805570
		Ram Offset 0x181806170
		Virtual Method Slot: 5

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlocksetTileWithLevel
			Default Value: 
	Method: GetEditorColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x01805840
		Ram Offset 0x181806440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifyByHeight
			Type: System.Boolean
			Default Value: False
	Method: ToCornerConfig:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlockCornerConfiguration
		File Offset 0x01805C00
		Ram Offset 0x181806800
		Virtual Method Slot: 65535
