Type: ProjectM.AssetGuid:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.AssetGuid>

	Field: _a
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _b
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: _c
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _d
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Method: get_IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E84810
		Ram Offset 0x185e85a10
		Virtual Method Slot: 65535

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x02644740
		Ram Offset 0x182645940
		Virtual Method Slot: 65535

	Method: NewGuid:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x05E83ED0
		Ram Offset 0x185e850d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040544A0
		Ram Offset 0x1840556a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: b
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: c
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: d
			Type: System.Int32
			Default Value: 
	Method: FromGuid:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x05E83D70
		Ram Offset 0x185e84f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: ToByteArray:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x05E84180
		Ram Offset 0x185e85380
		Virtual Method Slot: 65535

	Method: FromBytes:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x05E83BE0
		Ram Offset 0x185e84de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: b
			Type: System.Byte[]
			Default Value: 
	Method: GetResult:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x043AF390
		Ram Offset 0x1843b0590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: me
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: them
			Type: System.UInt32
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E83BA0
		Ram Offset 0x185e84da0
		Virtual Method Slot: 4

		Parameter 0:
			Name: g
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E84830
		Ram Offset 0x185e85a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E84870
		Ram Offset 0x185e85a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E83AE0
		Ram Offset 0x185e84ce0
		Virtual Method Slot: 0

		Parameter 0:
			Name: o
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E83E90
		Ram Offset 0x185e85090
		Virtual Method Slot: 2

	Method: ToGuid:
		Accessibility: Public
		Return Type: System.Guid
		File Offset 0x05E841C0
		Ram Offset 0x185e853c0
		Virtual Method Slot: 65535

	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E83A30
		Ram Offset 0x185e84c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: ValidString:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E84500
		Ram Offset 0x185e85700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hexString
			Type: System.String
			Default Value: 
	Method: FromString:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x05E83DB0
		Ram Offset 0x185e84fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hexString
			Type: System.String
			Default Value: 
	Method: ReadIntFromHex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x05E83FF0
		Ram Offset 0x185e851f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hexString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ReadByteFromHex:
		Accessibility: Private
		Return Type: System.Byte
		File Offset 0x05E83F60
		Ram Offset 0x185e85160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hexString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CharToHexValue:
		Accessibility: Private
		Return Type: System.Byte
		File Offset 0x05E83A00
		Ram Offset 0x185e84c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: charVal
			Type: System.Char
			Default Value: 
	Method: TryParse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E84380
		Ram Offset 0x185e85580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E842E0
		Ram Offset 0x185e854e0
		Virtual Method Slot: 3

	Method: WriteIntegerHexChars:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E84650
		Ram Offset 0x185e85850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: characters
			Type: System.Char[]
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: WriteByteChars:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E845C0
		Ram Offset 0x185e857c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: characters
			Type: System.Char[]
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 