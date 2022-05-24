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
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_SaveDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF6BE0
		Ram Offset 0x180ff7de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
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
		File Offset 0x03618E00
		Ram Offset 0x18361a000
		Virtual Method Slot: 12

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03618E40
		Ram Offset 0x18361a040
		Virtual Method Slot: 13

	Method: CreateShareData:
		Accessibility: Public
		Return Type: T
		File Offset 0x0194FC10
		Ram Offset 0x181950e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataName
			Type: System.String
			Default Value: 
	Method: RemoveNullAndDuplication:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194FC60
		Ram Offset 0x181950e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: Clone:
		Accessibility: Public
		Return Type: T
		File Offset 0x0194FB40
		Ram Offset 0x181950d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: T
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
