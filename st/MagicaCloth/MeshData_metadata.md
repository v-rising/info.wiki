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
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 65535

	Method: get_VertexHashCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02206C10
		Ram Offset 0x182207810
		Virtual Method Slot: 65535

	Method: get_WeightCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02206C20
		Ram Offset 0x182207820
		Virtual Method Slot: 65535

	Method: get_LineCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x006138D0
		Ram Offset 0x1806144d0
		Virtual Method Slot: 65535

	Method: get_TriangleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x007C9630
		Ram Offset 0x1807ca230
		Virtual Method Slot: 65535

	Method: get_BoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x019EF5B0
		Ram Offset 0x1819f01b0
		Virtual Method Slot: 65535

	Method: get_ChildCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02206A70
		Ram Offset 0x182207670
		Virtual Method Slot: 65535

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02203030
		Ram Offset 0x182203c30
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
		File Offset 0x02206790
		Ram Offset 0x182207390
		Virtual Method Slot: 11

	Method: GetVirtualToChildVertexDict:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.Int32, System.Collections.Generic.List`1<System.UInt32>>
		File Offset 0x02205A50
		Ram Offset 0x182206650
		Virtual Method Slot: 65535

	Method: ExtendSelection:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x02202870
		Ram Offset 0x182203470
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
		File Offset 0x022069F0
		Ram Offset 0x1822075f0
		Virtual Method Slot: 65535
