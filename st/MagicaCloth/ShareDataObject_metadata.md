Type: MagicaCloth.ShareDataObject:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		MagicaCloth.IDataVerify
		MagicaCloth.IDataHash

	Field: dataHash
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: dataVersion
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

	Method: set_SaveDataHash:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_SaveDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011386E0
		Ram Offset 0x1811392e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 10

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 11

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A88500
		Ram Offset 0x181a89100
		Virtual Method Slot: 12

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01A88540
		Ram Offset 0x181a89140
		Virtual Method Slot: 13

	Method: CreateShareData:
		Accessibility: Public
		Return Type: T
		File Offset 0x0200A8A0
		Ram Offset 0x18200b4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataName
			Type: System.String
			Default Value: 
	Method: RemoveNullAndDuplication:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0200A8F0
		Ram Offset 0x18200b4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: Clone:
		Accessibility: Public
		Return Type: T
		File Offset 0x0200A7D0
		Ram Offset 0x18200b3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: T
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
