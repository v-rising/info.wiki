Type: MagicaCloth.MeshUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaCloth.MeshUtility/TetraVertex
		MagicaCloth.MeshUtility/Tetra

	Method: ReplaceSkinnedMeshRendererToMeshRenderer:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x036C09F0
		Ram Offset 0x1836c1bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sren
			Type: UnityEngine.SkinnedMeshRenderer
			Default Value: 
		Parameter 1:
			Name: replaceSkinnedMeshRenderer
			Type: System.Boolean
			Default Value: 
	Method: CalcMeshWorldPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036BDC70
		Ram Offset 0x1836bee70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshData
			Type: MagicaCloth.MeshData
			Default Value: 
		Parameter 1:
			Name: boneList
			Type: System.Collections.Generic.List`1<UnityEngine.Transform>
			Default Value: 
		Parameter 2:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 4:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
	Method: CalcMeshWorldPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036BCE70
		Ram Offset 0x1836be070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ren
			Type: UnityEngine.Renderer
			Default Value: 
		Parameter 1:
			Name: mesh
			Type: UnityEngine.Mesh
			Default Value: 
		Parameter 2:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 4:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
	Method: CalcMeshLocalNormalTangent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036BC0A0
		Ram Offset 0x1836bd2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selectList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: vlist
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 2:
			Name: uvlist
			Type: UnityEngine.Vector2[]
			Default Value: 
		Parameter 3:
			Name: triangles
			Type: System.Int32[]
			Default Value: 
		Parameter 4:
			Name: lnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 5:
			Name: ltanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
	Method: GetTriangleToVertexLinkList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>>
		File Offset 0x036BFF30
		Ram Offset 0x1836c1130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vcnt
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: lineList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 2:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: GetVertexLinkList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>>
		File Offset 0x036C0750
		Ram Offset 0x1836c1950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vcnt
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: lineSet
			Type: System.Collections.Generic.HashSet`1<System.UInt32>
			Default Value: 
	Method: GetTriangleEdgePair:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.UInt32, System.Collections.Generic.List`1<System.Int32>>
		File Offset 0x036BFBE0
		Ram Offset 0x1836c0de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: AddTriangleEdge:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036BBF80
		Ram Offset 0x1836bd180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tindex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: triangleEdgeDict
			Type: System.Collections.Generic.Dictionary`2<System.UInt32, System.Collections.Generic.List`1<System.Int32>>
			Default Value: 
	Method: GetTrianglePackList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.UInt64>
		File Offset 0x036BFDA0
		Ram Offset 0x1836c0fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: ClosestPtBoneLine:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x036BF770
		Ram Offset 0x1836c0970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: lineWidth
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: d
			Type: UnityEngine.Vector3
			Default Value: 
	Method: GetUseBoneTransformList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x036C0330
		Ram Offset 0x1836c1530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bones
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: mesh
			Type: UnityEngine.Mesh
			Default Value: 
	Method: CalcTetraMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036BE390
		Ram Offset 0x1836bf590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: posList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 1:
			Name: tetraCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tetraIndexList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 3:
			Name: tetraSizeList
			Type: System.Collections.Generic.List`1<System.Single>
			Default Value: 
	Method: GetReplaceBone:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x036BFB50
		Ram Offset 0x1836c0d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 