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
		File Offset 0x01BF2D50
		Ram Offset 0x181bf3950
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
		File Offset 0x01BEFFD0
		Ram Offset 0x181bf0bd0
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
		File Offset 0x01BEF1D0
		Ram Offset 0x181befdd0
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
		File Offset 0x01BEE400
		Ram Offset 0x181bef000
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
		File Offset 0x01BF2290
		Ram Offset 0x181bf2e90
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
		File Offset 0x01BF2AB0
		Ram Offset 0x181bf36b0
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
		File Offset 0x01BF1F40
		Ram Offset 0x181bf2b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: AddTriangleEdge:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BEE2E0
		Ram Offset 0x181beeee0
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
		File Offset 0x01BF2100
		Ram Offset 0x181bf2d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: ClosestPtBoneLine:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01BF1AD0
		Ram Offset 0x181bf26d0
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
		File Offset 0x01BF2690
		Ram Offset 0x181bf3290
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
		File Offset 0x01BF06F0
		Ram Offset 0x181bf12f0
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
		File Offset 0x01BF1EB0
		Ram Offset 0x181bf2ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 