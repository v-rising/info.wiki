Type: ProjectM.Terrain.BlockCorners:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.BlockCorners>

	Static Field: Archetype_BaseBlock
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x0
		Has Default: False

	Field: C0
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: False

	Field: C1
		Type: System.UInt16
		Offset in Defining Type: 0x2
		Has Default: False

	Field: C2
		Type: System.UInt16
		Offset in Defining Type: 0x4
		Has Default: False

	Field: C3
		Type: System.UInt16
		Offset in Defining Type: 0x6
		Has Default: False

	Static Field: Archetype_DuoCase01_StraightWall
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: Archetype_DuoCase02_Corner1
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: Archetype_DuoCase03_Corner2
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: Archetype_DuoCase04_DoubleCorner
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: Archetype_TrioCase01
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: Archetype_TrioCase02
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: Archetype_TrioCase03
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: Archetype_TrioCase04
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x40
		Has Default: False

	Static Field: Archetype_TrioCase05
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x48
		Has Default: False

	Static Field: Archetype_TrioCase06
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x50
		Has Default: False

	Static Field: Archetype_TrioCase07
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x58
		Has Default: False

	Static Field: Archetype_TrioCase08
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x60
		Has Default: False

	Static Field: Archetype_TrioCase09
		Type: ProjectM.Terrain.BlockCorners
		Offset in Defining Type: 0x68
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D2430
		Ram Offset 0x1832d3630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c0
			Type: System.UInt16
			Default Value: 
		Parameter 1:
			Name: c1
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: c2
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: c3
			Type: System.UInt16
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1F60
		Ram Offset 0x1832d3160
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BlockCorners
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1EB0
		Ram Offset 0x1832d30b0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x032D1F90
		Ram Offset 0x1832d3190
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D2450
		Ram Offset 0x1832d3650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.BlockCorners
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.BlockCorners
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D2490
		Ram Offset 0x1832d3690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.BlockCorners
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.BlockCorners
			Default Value: 
	Method: ToBlockType:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainBlockType
		File Offset 0x032D2010
		Ram Offset 0x1832d3210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockTypeCount
			Type: System.UInt16
			Default Value: 
	Method: RotateClockwise:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlockCorners
		File Offset 0x032D1FD0
		Ram Offset 0x1832d31d0
		Virtual Method Slot: 65535

	Method: ToBaseBlockType:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainBaseBlockType
		File Offset 0x032D2000
		Ram Offset 0x1832d3200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxBlockLevel
			Type: System.Byte
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x032D2220
		Ram Offset 0x1832d3420
		Virtual Method Slot: 65535

	Method: <ToBlockType>g__AddDigit|24_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x032D21B0
		Ram Offset 0x1832d33b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetValue
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: power
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: digitValue
			Type: System.UInt64
			Default Value: 
		Parameter 3:
			Name: numberBase
			Type: System.UInt16
			Default Value: 