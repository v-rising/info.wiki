Type: MagicaCloth.SpringData:
	Base Class: 
		MagicaCloth.ShareDataObject

	Interfaces:

	Nested Types:
		MagicaCloth.SpringData/DeformerData

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: deformerData
		Type: MagicaCloth.SpringData/DeformerData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: initScale
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0361B510
		Ram Offset 0x18361c710
		Virtual Method Slot: 9

	Method: get_UseVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0361B550
		Ram Offset 0x18361c750
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 10

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x0361B530
		Ram Offset 0x18361c730
		Virtual Method Slot: 11

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
