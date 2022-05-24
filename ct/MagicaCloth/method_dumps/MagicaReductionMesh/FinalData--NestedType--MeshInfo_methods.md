Type: MeshInfo


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData/MeshInfo
	System.Int32 get_VertexCount()
		System.Collections.Generic.List`1<UnityEngine.Vector3> vertices = this.vertices
		System.Int32 _size = vertices._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.FinalData/MeshInfo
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
		System.Collections.Generic.List`1<UnityEngine.BoneWeight> list4 = new System.Collections.Generic.List`1<UnityEngine.BoneWeight>()

		list4..ctor()
		this.boneWeights = list4
		System.Collections.Generic.List`1<System.Int32> list5 = new System.Collections.Generic.List`1<System.Int32>()

		list5..ctor()
		this.parents = list5

		base..ctor()
		return


