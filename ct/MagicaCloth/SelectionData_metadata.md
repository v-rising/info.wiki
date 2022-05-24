Type: MagicaCloth.SelectionData:
	Base Class: 
		MagicaCloth.ShareDataObject

	Interfaces:

	Nested Types:
		MagicaCloth.SelectionData/DeformerSelection

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Invalid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: Move
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: Fixed
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Extend
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: selectionList
		Type: System.Collections.Generic.List`1<MagicaCloth.SelectionData/DeformerSelection>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_DeformerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03618DC0
		Ram Offset 0x183619fc0
		Virtual Method Slot: 65535

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03617B70
		Ram Offset 0x183618d70
		Virtual Method Slot: 9

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 10

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03618CE0
		Ram Offset 0x183619ee0
		Virtual Method Slot: 11

	Method: Compare:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03617A50
		Ram Offset 0x183618c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sel
			Type: MagicaCloth.SelectionData
			Default Value: 
	Method: GetSelectionData:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03617BB0
		Ram Offset 0x183618db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshData
			Type: MagicaCloth.MeshData
			Default Value: 
		Parameter 1:
			Name: childMeshDataList
			Type: System.Collections.Generic.List`1<MagicaCloth.MeshData>
			Default Value: 
	Method: GetSelection:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x03617FF0
		Ram Offset 0x1836191f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshData
			Type: MagicaCloth.MeshData
			Default Value: 
		Parameter 1:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dict
			Type: System.Collections.Generic.Dictionary`2<System.Int32, System.Collections.Generic.List`1<System.UInt32>>
			Default Value: 
		Parameter 3:
			Name: childMeshDataList
			Type: System.Collections.Generic.List`1<MagicaCloth.MeshData>
			Default Value: 
		Parameter 4:
			Name: hashList
			Type: System.Collections.Generic.List`1<System.Collections.Generic.Dictionary`2<System.UInt64, System.Int32>>
			Default Value: 
	Method: SetSelectionData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03618570
		Ram Offset 0x183619770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshData
			Type: MagicaCloth.MeshData
			Default Value: 
		Parameter 1:
			Name: selects
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 2:
			Name: childMeshDataList
			Type: System.Collections.Generic.List`1<MagicaCloth.MeshData>
			Default Value: 
	Method: GetSelectionVertexHashList:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.Collections.Generic.Dictionary`2<System.UInt64, System.Int32>>
		File Offset 0x03617D90
		Ram Offset 0x183618f90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03618D40
		Ram Offset 0x183619f40
		Virtual Method Slot: 65535
