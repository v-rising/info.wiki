Type: MagicaCloth.MeshData:
	Base Class: 
		MagicaCloth.ShareDataObject

	Interfaces:

	Nested Types:
		MagicaCloth.MeshData/VertexWeight
		MagicaCloth.MeshData/ChildData

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: isSkinning
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: vertexCount
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: vertexInfoList
		Type: System.UInt32[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: vertexWeightList
		Type: MagicaCloth.MeshData/VertexWeight[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: vertexHashList
		Type: System.UInt64[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: uvList
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: lineCount
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: lineList
		Type: System.Int32[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: triangleCount
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: triangleList
		Type: System.Int32[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: boneCount
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: vertexToTriangleInfoList
		Type: System.UInt32[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: vertexToTriangleIndexList
		Type: System.Int32[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: childDataList
		Type: System.Collections.Generic.List`1<MagicaCloth.MeshData/ChildData>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: baseScale
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x88
		Has Default: False

	Method: get_VertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535

	Method: get_VertexHashCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D503D0
		Ram Offset 0x183d515d0
		Virtual Method Slot: 65535

	Method: get_WeightCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D503E0
		Ram Offset 0x183d515e0
		Virtual Method Slot: 65535

	Method: get_LineCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C74630
		Ram Offset 0x180c75830
		Virtual Method Slot: 65535

	Method: get_TriangleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C81F80
		Ram Offset 0x180c83180
		Virtual Method Slot: 65535

	Method: get_BoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C82C30
		Ram Offset 0x180c83e30
		Virtual Method Slot: 65535

	Method: get_ChildCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D50230
		Ram Offset 0x183d51430
		Virtual Method Slot: 65535

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D4C7F0
		Ram Offset 0x183d4d9f0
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
		File Offset 0x03D4FF50
		Ram Offset 0x183d51150
		Virtual Method Slot: 11

	Method: GetVirtualToChildVertexDict:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.Int32, System.Collections.Generic.List`1<System.UInt32>>
		File Offset 0x03D4F210
		Ram Offset 0x183d50410
		Virtual Method Slot: 65535

	Method: ExtendSelection:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03D4C030
		Ram Offset 0x183d4d230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: originalSelection
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: extendNext
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: extendWeight
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D501B0
		Ram Offset 0x183d513b0
		Virtual Method Slot: 65535
