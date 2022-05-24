Type: FinalData


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Boolean get_IsValid()
		System.Collections.Generic.List`1<UnityEngine.Vector3> vertices = this.vertices
		System.Boolean local2 =  > 0
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Int32 get_VertexCount()
		System.Collections.Generic.List`1<UnityEngine.Vector3> vertices = this.vertices
		System.Int32 _size = vertices._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Int32 get_LineCount()
		System.Collections.Generic.List`1<System.Int32> lines = this.lines
		System.Int32 _size = lines._size
		_size -= il2cppMethodInfo
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Int32 get_TriangleCount()
		System.Collections.Generic.List`1<System.Int32> triangles = this.triangles
		il2cppMethodInfo += il2cppMethodInfo
		return il2cppMethodInfo
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Int32 get_TetraCount()
		System.Collections.Generic.List`1<System.Int32> tetras = this.tetras
		System.Int32 _size = tetras._size
		_size += il2cppMethodInfo
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Int32 get_BoneCount()
		System.Collections.Generic.List`1<UnityEngine.Transform> bones = this.bones
		System.Int32 _size = bones._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Boolean get_IsSkinning()
		return True



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Int32 get_MeshCount()
		System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshInfo> meshList = this.meshList
		System.Int32 _size = meshList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		this.vertices = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		this.normals = list2
		System.Collections.Generic.List`1<UnityEngine.Vector4> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector4>()

		list3..ctor()
		this.tangents = list3
		System.Collections.Generic.List`1<UnityEngine.Vector2> list4 = new System.Collections.Generic.List`1<UnityEngine.Vector2>()

		list4..ctor()
		this.uvs = list4
		System.Collections.Generic.List`1<UnityEngine.BoneWeight> list5 = new System.Collections.Generic.List`1<UnityEngine.BoneWeight>()

		list5..ctor()
		this.boneWeights = list5
		System.Collections.Generic.List`1<UnityEngine.Matrix4x4> list6 = new System.Collections.Generic.List`1<UnityEngine.Matrix4x4>()

		list6..ctor()
		this.bindPoses = list6
		System.Collections.Generic.List`1<UnityEngine.Transform> list7 = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list7..ctor()
		this.bones = list7
		System.Collections.Generic.List`1<System.Int32> list8 = new System.Collections.Generic.List`1<System.Int32>()

		list8..ctor()
		this.lines = list8
		System.Collections.Generic.List`1<System.Int32> list9 = new System.Collections.Generic.List`1<System.Int32>()

		list9..ctor()
		this.triangles = list9
		System.Collections.Generic.List`1<System.Int32> list10 = new System.Collections.Generic.List`1<System.Int32>()

		list10..ctor()
		this.tetras = list10
		System.Collections.Generic.List`1<System.Single> list11 = new System.Collections.Generic.List`1<System.Single>()

		list11..ctor()
		this.tetraSizes = list11
		System.Collections.Generic.List`1<UnityEngine.Matrix4x4> list12 = new System.Collections.Generic.List`1<UnityEngine.Matrix4x4>()

		list12..ctor()
		this.vertexBindPoses = list12
		System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshIndexData> list13 = new System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshIndexData>()

		list13..ctor()
		this.vertexToMeshIndexList = list13
		System.Collections.Generic.List`1<System.Int32> list14 = new System.Collections.Generic.List`1<System.Int32>()

		list14..ctor()
		this.vertexToTriangleCountList = list14
		System.Collections.Generic.List`1<System.Int32> list15 = new System.Collections.Generic.List`1<System.Int32>()

		list15..ctor()
		this.vertexToTriangleStartList = list15
		System.Collections.Generic.List`1<System.Int32> list16 = new System.Collections.Generic.List`1<System.Int32>()

		list16..ctor()
		this.vertexToTriangleIndexList = list16
		System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshInfo> list17 = new System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshInfo>()

		list17..ctor()
		this.meshList = list17

		base..ctor()
		return


