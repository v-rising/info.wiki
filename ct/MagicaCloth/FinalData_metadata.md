Type: MagicaReductionMesh.FinalData:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaReductionMesh.FinalData/MeshIndexData
		MagicaReductionMesh.FinalData/MeshInfo

	Field: vertices
		Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: normals
		Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: tangents
		Type: System.Collections.Generic.List`1<UnityEngine.Vector4>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: uvs
		Type: System.Collections.Generic.List`1<UnityEngine.Vector2>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: boneWeights
		Type: System.Collections.Generic.List`1<UnityEngine.BoneWeight>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: bindPoses
		Type: System.Collections.Generic.List`1<UnityEngine.Matrix4x4>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: bones
		Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: lines
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: triangles
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: tetras
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: tetraSizes
		Type: System.Collections.Generic.List`1<System.Single>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: vertexBindPoses
		Type: System.Collections.Generic.List`1<UnityEngine.Matrix4x4>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: vertexToMeshIndexList
		Type: System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshIndexData>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: vertexToTriangleCountList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: vertexToTriangleStartList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: vertexToTriangleIndexList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: meshList
		Type: System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshInfo>
		Offset in Defining Type: 0x90
		Has Default: False

	Method: get_IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B11D00
		Ram Offset 0x183b12f00
		Virtual Method Slot: 65535

	Method: get_VertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B11E80
		Ram Offset 0x183b13080
		Virtual Method Slot: 65535

	Method: get_LineCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B11D50
		Ram Offset 0x183b12f50
		Virtual Method Slot: 65535

	Method: get_TriangleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B11E30
		Ram Offset 0x183b13030
		Virtual Method Slot: 65535

	Method: get_TetraCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B11DE0
		Ram Offset 0x183b12fe0
		Virtual Method Slot: 65535

	Method: get_BoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B11CC0
		Ram Offset 0x183b12ec0
		Virtual Method Slot: 65535

	Method: get_IsSkinning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 65535

	Method: get_MeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B11DA0
		Ram Offset 0x183b12fa0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B11890
		Ram Offset 0x183b12a90
		Virtual Method Slot: 65535
