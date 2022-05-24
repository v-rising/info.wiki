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
		File Offset 0x01A884C0
		Ram Offset 0x181a890c0
		Virtual Method Slot: 65535

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A87270
		Ram Offset 0x181a87e70
		Virtual Method Slot: 9

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 10

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01A883E0
		Ram Offset 0x181a88fe0
		Virtual Method Slot: 11

	Method: Compare:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A87150
		Ram Offset 0x181a87d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sel
			Type: MagicaCloth.SelectionData
			Default Value: 
	Method: GetSelectionData:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01A872B0
		Ram Offset 0x181a87eb0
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
		File Offset 0x01A876F0
		Ram Offset 0x181a882f0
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
		File Offset 0x01A87C70
		Ram Offset 0x181a88870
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
		File Offset 0x01A87490
		Ram Offset 0x181a88090
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A88440
		Ram Offset 0x181a89040
		Virtual Method Slot: 65535
