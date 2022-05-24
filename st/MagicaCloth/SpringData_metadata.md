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
		File Offset 0x01A8AC10
		Ram Offset 0x181a8b810
		Virtual Method Slot: 9

	Method: get_UseVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A8AC50
		Ram Offset 0x181a8b850
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 10

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01A8AC30
		Ram Offset 0x181a8b830
		Virtual Method Slot: 11

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
