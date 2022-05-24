Type: MagicaReductionMesh.NearPointReduction:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaReductionMesh.NearPointReduction/Point

	Field: meshData
		Type: MagicaReductionMesh.MeshData
		Offset in Defining Type: 0x10
		Has Default: False

	Field: pointList
		Type: System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: gridMap
		Type: System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: gridSize
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: searchRadius
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: nearPointDict
		Type: System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF5240
		Ram Offset 0x181bf5e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: radius
			Type: System.Single
			Default Value: 0.05
	Method: get_PointCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01BF5370
		Ram Offset 0x181bf5f70
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF3C00
		Ram Offset 0x181bf4800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshData
			Type: MagicaReductionMesh.MeshData
			Default Value: 
	Method: Reduction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF4060
		Ram Offset 0x181bf4c60
		Virtual Method Slot: 65535

	Method: AddPoint:
		Accessibility: Private
		Return Type: MagicaReductionMesh.NearPointReduction/Point
		File Offset 0x01BF3B30
		Ram Offset 0x181bf4730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sv
			Type: MagicaReductionMesh.MeshData/ShareVertex
			Default Value: 
		Parameter 1:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: AddGrid:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BF3950
		Ram Offset 0x181bf4550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.NearPointReduction/Point
			Default Value: 
	Method: RemoveGrid:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BF45E0
		Ram Offset 0x181bf51e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.NearPointReduction/Point
			Default Value: 
	Method: Move:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BF4000
		Ram Offset 0x181bf4c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.NearPointReduction/Point
			Default Value: 
		Parameter 1:
			Name: newpos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Remove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BF4780
		Ram Offset 0x181bf5380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.NearPointReduction/Point
			Default Value: 
	Method: GetGridPos:
		Accessibility: Family
		Return Type: UnityEngine.Vector3Int
		File Offset 0x01BF3E10
		Ram Offset 0x181bf4a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SearchNearPointAll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BF47F0
		Ram Offset 0x181bf53f0
		Virtual Method Slot: 65535

	Method: SearchNearPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BF4A90
		Ram Offset 0x181bf5690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: MagicaReductionMesh.NearPointReduction/Point
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: ignorePoint
			Type: MagicaReductionMesh.NearPointReduction/Point
			Default Value: 
	Method: GetNearPointPair:
		Accessibility: Private
		Return Type: MagicaReductionMesh.NearPointReduction/Point
		File Offset 0x01BF3E90
		Ram Offset 0x181bf4a90
		Virtual Method Slot: 65535
