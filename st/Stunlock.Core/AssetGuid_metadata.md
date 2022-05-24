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
		File Offset 0x0455F3C0
		Ram Offset 0x18455ffc0
		Virtual Method Slot: 65535

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x00E0A610
		Ram Offset 0x180e0b210
		Virtual Method Slot: 65535

	Method: NewGuid:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x0455EA80
		Ram Offset 0x18455f680
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027F6120
		Ram Offset 0x1827f6d20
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
		File Offset 0x0455E920
		Ram Offset 0x18455f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: ToByteArray:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0455ED30
		Ram Offset 0x18455f930
		Virtual Method Slot: 65535

	Method: FromBytes:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x0455E790
		Ram Offset 0x18455f390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: b
			Type: System.Byte[]
			Default Value: 
	Method: GetResult:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02BE7860
		Ram Offset 0x182be8460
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
		File Offset 0x0455E750
		Ram Offset 0x18455f350
		Virtual Method Slot: 4

		Parameter 0:
			Name: g
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455F3E0
		Ram Offset 0x18455ffe0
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
		File Offset 0x0455F420
		Ram Offset 0x184560020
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
		File Offset 0x0455E690
		Ram Offset 0x18455f290
		Virtual Method Slot: 0

		Parameter 0:
			Name: o
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0455EA40
		Ram Offset 0x18455f640
		Virtual Method Slot: 2

	Method: ToGuid:
		Accessibility: Public
		Return Type: System.Guid
		File Offset 0x0455ED70
		Ram Offset 0x18455f970
		Virtual Method Slot: 65535

	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0455E5E0
		Ram Offset 0x18455f1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: ValidString:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455F0B0
		Ram Offset 0x18455fcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hexString
			Type: System.String
			Default Value: 
	Method: FromString:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x0455E960
		Ram Offset 0x18455f560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hexString
			Type: System.String
			Default Value: 
	Method: ReadIntFromHex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0455EBA0
		Ram Offset 0x18455f7a0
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
		File Offset 0x0455EB10
		Ram Offset 0x18455f710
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
		File Offset 0x0455E5B0
		Ram Offset 0x18455f1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: charVal
			Type: System.Char
			Default Value: 
	Method: TryParse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455EF30
		Ram Offset 0x18455fb30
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
		File Offset 0x0455EE90
		Ram Offset 0x18455fa90
		Virtual Method Slot: 3

	Method: WriteIntegerHexChars:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0455F200
		Ram Offset 0x18455fe00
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
		File Offset 0x0455F170
		Ram Offset 0x18455fd70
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