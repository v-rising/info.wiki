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
		File Offset 0x01A7DF10
		Ram Offset 0x181a7eb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Single
			Default Value: 
	Method: get_PointCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7DFE0
		Ram Offset 0x181a7ebe0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7D130
		Ram Offset 0x181a7dd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshData
			Type: MagicaReductionMesh.MeshData
			Default Value: 
	Method: Reduction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7D530
		Ram Offset 0x181a7e130
		Virtual Method Slot: 65535

	Method: AddPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A7D070
		Ram Offset 0x181a7dc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sv
			Type: MagicaReductionMesh.MeshData/ShareVertex
			Default Value: 
	Method: GetPoint:
		Accessibility: Private
		Return Type: MagicaReductionMesh.PolygonLinkReduction/Point
		File Offset 0x01A7D4A0
		Ram Offset 0x181a7e0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sv
			Type: MagicaReductionMesh.MeshData/ShareVertex
			Default Value: 
	Method: Remove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A7DB70
		Ram Offset 0x181a7e770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.PolygonLinkReduction/Point
			Default Value: 
	Method: SearchNearPointAll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A7DBF0
		Ram Offset 0x181a7e7f0
		Virtual Method Slot: 65535

	Method: SearchNearPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A7DD00
		Ram Offset 0x181a7e900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.PolygonLinkReduction/Point
			Default Value: 
	Method: GetNearPointPair:
		Accessibility: Private
		Return Type: MagicaReductionMesh.PolygonLinkReduction/Point
		File Offset 0x01A7D330
		Ram Offset 0x181a7df30
		Virtual Method Slot: 65535
