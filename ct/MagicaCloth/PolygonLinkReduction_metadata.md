Type: MagicaReductionMesh.PolygonLinkReduction:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaReductionMesh.PolygonLinkReduction/Point

	Field: meshData
		Type: MagicaReductionMesh.MeshData
		Offset in Defining Type: 0x10
		Has Default: False

	Field: reductionLength
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: pointList
		Type: System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: pointDict
		Type: System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360E880
		Ram Offset 0x18360fa80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Single
			Default Value: 
	Method: get_PointCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0360E950
		Ram Offset 0x18360fb50
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360DAA0
		Ram Offset 0x18360eca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshData
			Type: MagicaReductionMesh.MeshData
			Default Value: 
	Method: Reduction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360DEA0
		Ram Offset 0x18360f0a0
		Virtual Method Slot: 65535

	Method: AddPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0360D9E0
		Ram Offset 0x18360ebe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sv
			Type: MagicaReductionMesh.MeshData/ShareVertex
			Default Value: 
	Method: GetPoint:
		Accessibility: Private
		Return Type: MagicaReductionMesh.PolygonLinkReduction/Point
		File Offset 0x0360DE10
		Ram Offset 0x18360f010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sv
			Type: MagicaReductionMesh.MeshData/ShareVertex
			Default Value: 
	Method: Remove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0360E4E0
		Ram Offset 0x18360f6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.PolygonLinkReduction/Point
			Default Value: 
	Method: SearchNearPointAll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0360E560
		Ram Offset 0x18360f760
		Virtual Method Slot: 65535

	Method: SearchNearPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0360E670
		Ram Offset 0x18360f870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.PolygonLinkReduction/Point
			Default Value: 
	Method: GetNearPointPair:
		Accessibility: Private
		Return Type: MagicaReductionMesh.PolygonLinkReduction/Point
		File Offset 0x0360DCA0
		Ram Offset 0x18360eea0
		Virtual Method Slot: 65535
