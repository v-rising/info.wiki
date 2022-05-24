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
		File Offset 0x02644740
		Ram Offset 0x182645940
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CEA240
		Ram Offset 0x180ceb440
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
		File Offset 0x032D49C0
		Ram Offset 0x1832d5bc0
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D46F0
		Ram Offset 0x1832d58f0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D45C0
		Ram Offset 0x1832d57c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlocksetTileWithLevel
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D4AA0
		Ram Offset 0x1832d5ca0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x032D4BB0
		Ram Offset 0x1832d5db0
		Virtual Method Slot: 3

	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x032D4470
		Ram Offset 0x1832d5670
		Virtual Method Slot: 5

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlocksetTileWithLevel
			Default Value: 
	Method: GetEditorColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x032D4740
		Ram Offset 0x1832d5940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifyByHeight
			Type: System.Boolean
			Default Value: False
	Method: ToCornerConfig:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlockCornerConfiguration
		File Offset 0x032D4B00
		Ram Offset 0x1832d5d00
		Virtual Method Slot: 65535
