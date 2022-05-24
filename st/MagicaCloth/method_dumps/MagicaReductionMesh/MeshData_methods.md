Type: MeshData


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 get_VertexCount()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		System.Int32 _size = shareVertexList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 get_LineCount()
		System.Collections.Generic.Dictionary`2<System.UInt32,MagicaReductionMesh.MeshData/Line> lineDict = this.lineDict

		System.Int32 count = lineDict.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 get_TriangleCount()
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict = this.triangleDict

		System.Int32 count = triangleDict.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 get_TetraCount()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra> tetraList = this.tetraList
		System.Int32 _size = tetraList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 get_MeshCount()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo> meshInfoList = this.meshInfoList
		System.Int32 _size = meshInfoList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Single get_WeightPow()
		System.Single weightPow = this.weightPow
		return weightPow



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void set_WeightPow(System.Single value)
		this.weightPow = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 get_MaxWeightCount()
		System.Int32 maxWeightCount = this.maxWeightCount
		return maxWeightCount



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void set_MaxWeightCount(System.Int32 value)
		this.maxWeightCount = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Single get_SameSurfaceAngle()
		System.Single sameSurfaceAngle = this.sameSurfaceAngle
		return sameSurfaceAngle



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void set_SameSurfaceAngle(System.Single value)
		this.sameSurfaceAngle = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Boolean get_RemoveSameTrianglePair()
		System.Boolean removeSameTrianglePair = this.removeSameTrianglePair
		return removeSameTrianglePair



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void set_RemoveSameTrianglePair(System.Boolean value)
		this.removeSameTrianglePair = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Single get_RemoveSameTrianglePairAngle()
		System.Single removeSameTrianglePairAngle = this.removeSameTrianglePairAngle
		return removeSameTrianglePairAngle



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void set_RemoveSameTrianglePairAngle(System.Single value)
		this.removeSameTrianglePairAngle = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 AddMesh(System.Boolean isSkinning, UnityEngine.Mesh mesh, System.Collections.Generic.List`1<UnityEngine.Transform> bones, UnityEngine.Matrix4x4[] bindPoseList, UnityEngine.BoneWeight[] boneWeightList)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Implicit(mesh) //(Object exists)

		UnityEngine.Debug.Assert(boolean) //(Boolean condition)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo> meshInfoList = this.meshInfoList

		System.Int32 int32 = System.Linq.Enumerable.Count<MagicaReductionMesh.MeshData/MeshInfo>(meshInfoList) //(IEnumerable`1 source)
		MagicaReductionMesh.MeshData/MeshInfo meshInfo = new MagicaReductionMesh.MeshData/MeshInfo()

		meshInfo..ctor()
		meshInfo.index = int32
		meshInfo.mesh = mesh

		System.Int32 vertexCount = mesh.vertexCount
		meshInfo.vertexCount = vertexCount
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo> meshInfoList2 = this.meshInfoList

		meshInfoList2.Add(meshInfo) //(T item)

		this.CalcMeshWorldPositionNormalTangent()
		  = local6.
		  = local6.
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()

		if (bones != 0)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<UnityEngine.Transform> boneList = this.boneList

		        System.Int32 int322 = boneList.IndexOf(local7) //(T item)
		        System.Collections.Generic.List`1<UnityEngine.Transform> boneList2 = this.boneList

		        boneList2.Add(local7) //(T item)
		        System.Collections.Generic.List`1<UnityEngine.Transform> boneList3 = this.boneList
		        System.Int32 _size = boneList3._size

		        list.Add(_size) //(T item)
		    endif
            
		    ulong local34 = 0

		    .Dispose()

		    if (meshInfo != 0)
                goto INSN_1821FC6C3
            endif
		endif
        

		UnityEngine.Vector2[] uv = mesh.uv

		if (uv != 0)
            goto INSN_1821FBE21
        endif

		INSN_1821FBE21:
		  = local6.
		System.Boolean local37 = uv.Length == uv
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		System.Int32 _size2 = shareVertexList._size
		ulong local41 = 0

		while (local6 < )
		    MagicaReductionMesh.MeshData/Vertex vertex = new MagicaReductionMesh.MeshData/Vertex()

		    vertex..ctor()
		    vertex.meshIndex = int32
		    vertex.vertexIndex = local6
		    ulong local44 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local6.
		    vertex.wpos.z = int32

		    if ( > 0)
		        ulong local45 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local6.
		        vertex.wnor.z = int32
		    endif
            

		    if ( <= 0)
                goto INSN_1821FBFA8
            endif
		    ulong local46 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local6.

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector4.op_Implicit()
		    System.Single single = vector3.z
		    vertex.wtan.z = single
		    ulong local50 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local6.
		    vertex.tanw = 

		    INSN_1821FBFA8:

		    if ( == 0)
                goto INSN_1821FBFE2
            endif
		    UnityEngine.Vector2 vector2 = uv[local6]
		    vertex.uv = vector2
		    vertex.uv.y = 

		    INSN_1821FBFE2:
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> originalVertexList = this.originalVertexList

		    originalVertexList.Add(vertex) //(T item)
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList = meshInfo.vertexList

		    vertexList.Add(vertex) //(T item)

		    if ( != 0)
                goto INSN_1821FC074
            endif
		    MagicaReductionMesh.MeshData/WeightData weightData = new MagicaReductionMesh.MeshData/WeightData()

		    weightData..ctor()
		    weightData.boneIndex = local6
		    weightData.boneWeight = 1
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> boneWeightList = vertex.boneWeightList

		    INSN_1821FC074:
		    local6 += 1

		    [instruction error - managed method being called is null]

		    if (vector2 <= local41)
                goto INSN_1821FC143
            endif
		    MagicaReductionMesh.MeshData/WeightData weightData2 = new MagicaReductionMesh.MeshData/WeightData()

		    weightData2..ctor()

		    [instruction error - managed method being called is null]
		    weightData2.boneIndex = weightData2

		    [instruction error - managed method being called is null]
		    weightData2.boneWeight = vector2
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> boneWeightList2 = vertex.boneWeightList

		    boneWeightList2.Add(weightData2) //(T item)

		    INSN_1821FC143:

		    [instruction error - managed method being called is null]

		    if (vector2 <= local41)
                goto INSN_1821FC1D5
            endif
		    MagicaReductionMesh.MeshData/WeightData weightData3 = new MagicaReductionMesh.MeshData/WeightData()

		    weightData3..ctor()

		    [instruction error - managed method being called is null]
		    weightData3.boneIndex = weightData3

		    [instruction error - managed method being called is null]
		    weightData3.boneWeight = vector2
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> boneWeightList3 = vertex.boneWeightList

		    boneWeightList3.Add(weightData3) //(T item)

		    INSN_1821FC1D5:

		    [instruction error - managed method being called is null]

		    if (vector2 <= local41)
                goto INSN_1821FC267
            endif
		    MagicaReductionMesh.MeshData/WeightData weightData4 = new MagicaReductionMesh.MeshData/WeightData()

		    weightData4..ctor()

		    [instruction error - managed method being called is null]
		    weightData4.boneIndex = weightData4

		    [instruction error - managed method being called is null]
		    weightData4.boneWeight = vector2
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> boneWeightList4 = vertex.boneWeightList

		    boneWeightList4.Add(weightData4) //(T item)

		    INSN_1821FC267:

		    [instruction error - managed method being called is null]

		    if (vector2 <= local41)
                goto INSN_1821FC2F9
            endif
		    MagicaReductionMesh.MeshData/WeightData weightData5 = new MagicaReductionMesh.MeshData/WeightData()

		    weightData5..ctor()

		    System.Int32 boneIndex3 = .boneIndex3
		    weightData5.boneIndex = boneIndex3

		    [instruction error - managed method being called is null]
		    weightData5.boneWeight = vector2
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> boneWeightList5 = vertex.boneWeightList

		    boneWeightList5.Add(weightData5) //(T item)

		    INSN_1821FC2F9:
		    MagicaReductionMesh.MeshData/ShareVertex shareVertex = new MagicaReductionMesh.MeshData/ShareVertex()

		    shareVertex..ctor()
		    System.Single single2 = vertex.wpos.z
		    shareVertex.wpos.z = single2
		    System.Single single3 = vertex.wnor.z
		    shareVertex.wnor.z = single3
		    System.Single single4 = vertex.wtan.z
		    shareVertex.wtan.z = single4
		    shareVertex.tanw = -1
		    UnityEngine.Vector2 vector22 = vertex.uv
		    System.Single single5 = vertex.uv.y
		    shareVertex.uv = vector22
		    shareVertex.uv.y = single5
		    _size2 += local6
		    shareVertex.sindex = _size2
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList2 = shareVertex.vertexList

		    vertexList2.Add(vertex) //(T item)
		    System.Int32 sindex = shareVertex.sindex
		    vertex.parentIndex = sindex
		    MagicaReductionMesh.ReductionMesh parent = this.parent
		    System.Single weightPow = this.weightPow
		    MagicaReductionMesh.ReductionMesh/ReductionWeightMode WeightMode = parent.<WeightMode>k__BackingField

		    shareVertex.CalcBoneWeight(WeightMode, weightPow) //(ReductionWeightMode weightMode, Single weightPow)
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList

		    shareVertexList2.Add(shareVertex) //(T item)
		    local6 += 1
		    local6 += 12
		endwhile
        
		ulong local96 = 0

		System.Int32[] triangles = .triangles
		local96 += local96

		if (local96 <= 0)
            goto INSN_1821FC688
        endif
		System.Int32 length = triangles.Length
		System.Int32 1 = 1
		System.Int32 int323 = triangles[]
		System.Int32 2 = 2
		System.Int32 int324 = triangles[]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		System.Int32 int325 = triangles[local6]
		int325 += _size2
		ulong local104 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		T[] _items = shareVertexList3._items
		T t = _items[int325]
		ulong local108 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList5 = this.shareVertexList
		T[] _items2 = shareVertexList4._items
		T t2 = _items2[int325]
		int324 += _size2
		ulong local112 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = shareVertexList5._items
		T t3 = _items3[int324]
		  = .
		  = .
		  = .

		System.UInt64 uInt64 = MagicaReductionMesh.Utility.PackTriple()
		throw new System.NullReferenceException()

		if (local117 != 0)
            goto INSN_1821FC65E
        endif

		t.AddLink()

		t.AddLink()

		t2.AddLink()

		t2.AddLink()

		t3.AddLink()

		t3.AddLink()
		MagicaReductionMesh.MeshData/Triangle triangle = new MagicaReductionMesh.MeshData/Triangle()

		triangle..ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList6 = triangle.shareVertexList

		shareVertexList6.Add()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList7 = triangle.shareVertexList

		shareVertexList7.Add()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList8 = triangle.shareVertexList

		shareVertexList8.Add()
		throw new System.NullReferenceException()

		INSN_1821FC65E:
		local6 += 1
		local6 += 3

		INSN_1821FC688:
		return int32
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1821FC6C3:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Int32 AddMesh(UnityEngine.Transform root, System.Collections.Generic.List`1<UnityEngine.Vector3> posList, System.Collections.Generic.List`1<UnityEngine.Vector3> norList, System.Collections.Generic.List`1<UnityEngine.Vector4> tanList, System.Collections.Generic.List`1<UnityEngine.Vector2> uvList, System.Collections.Generic.List`1<System.Int32> triangleList)
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(root, local8) //(Object x, Object y)

		UnityEngine.Debug.Assert(boolean) //(Boolean condition)
		System.Boolean local11 = posList != 0

		UnityEngine.Debug.Assert(local11) //(Boolean condition)
		System.Boolean local13 =  > 0

		UnityEngine.Debug.Assert(local13) //(Boolean condition)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo> meshInfoList = this.meshInfoList

		System.Int32 int32 = System.Linq.Enumerable.Count<MagicaReductionMesh.MeshData/MeshInfo>(meshInfoList) //(IEnumerable`1 source)
		MagicaReductionMesh.MeshData/MeshInfo meshInfo = new MagicaReductionMesh.MeshData/MeshInfo()

		meshInfo..ctor()
		meshInfo.index = int32
		ulong local19 = 0
		meshInfo.mesh = local19
		System.Int32 _size = posList._size
		meshInfo.vertexCount = _size
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo> meshInfoList2 = this.meshInfoList

		meshInfoList2.Add(meshInfo) //(T item)
		System.Collections.Generic.List`1<UnityEngine.Transform> boneList = this.boneList

		System.Int32 int322 = boneList.IndexOf(root) //(T item)
		System.Collections.Generic.List`1<UnityEngine.Transform> boneList2 = this.boneList

		boneList2.Add(root) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		System.Int32 _size2 = shareVertexList._size
		System.Int64 local28 = 32

		while (local19 < )
		    MagicaReductionMesh.MeshData/Vertex vertex = new MagicaReductionMesh.MeshData/Vertex()

		    vertex..ctor()
		    vertex.meshIndex = int32
		    vertex.vertexIndex = local19
		    ulong local31 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = posList._items
		    vertex.wpos.z = _items

		    if (constant58 != 0)
		        ulong local33 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    else

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		        System.Single single = up.z
		    endif
            
		    vertex.wnor.z = single

		    if (constant53 == 0)
                goto INSN_1821FCC1C
            endif
		    ulong local37 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_1821FCC1C:
		    ulong local38 = 0

		    [instruction error - managed method being called is null]

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector4.op_Implicit()
		    System.Single single2 = vector3.z
		    vertex.wtan.z = single2

		    if (constant53 == 0)
                goto INSN_1821FCC93
            endif
		    ulong local45 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_1821FCC93:
		    vertex.tanw = constant55

		    if (constant70 == 0)
                goto INSN_1821FCCBB
            endif

		    INSN_1821FCCBB:
		    ulong local46 = 0

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero
		    vertex.uv = zero
		    vertex.uv.y = 0
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> originalVertexList = this.originalVertexList

		    originalVertexList.Add(vertex) //(T item)
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList = meshInfo.vertexList

		    vertexList.Add(vertex) //(T item)
		    MagicaReductionMesh.MeshData/WeightData weightData = new MagicaReductionMesh.MeshData/WeightData()

		    weightData..ctor()
		    weightData.boneIndex = 0
		    weightData.boneWeight = 1
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> boneWeightList = vertex.boneWeightList

		    boneWeightList.Add(weightData) //(T item)
		    MagicaReductionMesh.MeshData/ShareVertex shareVertex = new MagicaReductionMesh.MeshData/ShareVertex()

		    shareVertex..ctor()
		    System.Single single3 = vertex.wpos.z
		    shareVertex.wpos.z = single3
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList2 = shareVertex.vertexList
		    System.Single single4 = vertex.wnor.z
		    shareVertex.wnor.z = single4
		    System.Single single5 = vertex.wtan.z
		    shareVertex.wtan.z = single5
		    _size2 += local19
		    shareVertex.tanw = -1
		    UnityEngine.Vector2 vector2 = vertex.uv
		    System.Single single6 = vertex.uv.y
		    shareVertex.uv = vector2
		    shareVertex.uv.y = single6
		    shareVertex.sindex = _size2

		    vertexList2.Add(vertex) //(T item)
		    System.Int32 sindex = shareVertex.sindex
		    vertex.parentIndex = sindex
		    MagicaReductionMesh.ReductionMesh parent = this.parent
		    System.Single weightPow = this.weightPow
		    MagicaReductionMesh.ReductionMesh/ReductionWeightMode WeightMode = parent.<WeightMode>k__BackingField

		    shareVertex.CalcBoneWeight(WeightMode, weightPow) //(ReductionWeightMode weightMode, Single weightPow)
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList

		    shareVertexList2.Add(shareVertex) //(T item)
		    local19 += 1
		    local28 += 16
		    local19 += 12
		endwhile
        

		if (constant89 == 0)
            goto INSN_1821FD0E2
        endif
		shareVertex += shareVertex

		if (shareVertex <= 0)
            goto INSN_1821FD0E2
        endif
		System.Int64 local69 = 2
		ulong local70 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.UInt32 local71 = local69 - 1
		ulong local72 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		ulong local73 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		ulong local75 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		T[] _items2 = shareVertexList3._items
		T t = _items2[]
		local71 += _size2
		ulong local79 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList5 = this.shareVertexList
		T[] _items3 = shareVertexList4._items
		T t2 = _items3[local71]
		local71 += _size2
		ulong local83 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items4 = shareVertexList5._items
		T t3 = _items4[local71]
		  = .
		  = .
		  = .

		System.UInt64 uInt64 = MagicaReductionMesh.Utility.PackTriple()
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict = this.triangleDict
		throw new System.NullReferenceException()

		if (local89 != 0)
            goto INSN_1821FD0C2
        endif

		t.AddLink()

		t.AddLink()

		t2.AddLink()

		t2.AddLink()

		t3.AddLink()

		t3.AddLink()
		MagicaReductionMesh.MeshData/Triangle triangle = new MagicaReductionMesh.MeshData/Triangle()

		triangle..ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList6 = triangle.shareVertexList

		shareVertexList6.Add()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList7 = triangle.shareVertexList

		shareVertexList7.Add()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList8 = triangle.shareVertexList

		shareVertexList8.Add()
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict2 = this.triangleDict
		throw new System.NullReferenceException()

		INSN_1821FD0C2:
		local69 += 3
		local19 += 1
		local28 += 12

		INSN_1821FD0E2:
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CombineVertex(MagicaReductionMesh.MeshData/ShareVertex sv0, MagicaReductionMesh.MeshData/ShareVertex sv1)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList = sv0.vertexList
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList2 = sv1.vertexList

		vertexList.AddRange(vertexList2) //(IEnumerable`1 collection)
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet = sv0.linkShareVertexSet

		System.Boolean boolean = linkShareVertexSet.Remove(sv1) //(T item)
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet2 = sv1.linkShareVertexSet

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    if (local3 != sv0)
		        System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet3 = sv0.linkShareVertexSet

		        System.Boolean boolean3 = linkShareVertexSet3.Add(local3) //(T item)
		    endif
            
		    local4 += 1

		    .Dispose()

		    if (constant29 != 0)
                goto INSN_1821FFEA0
            endif

		    if (local4 == 0)
                goto INSN_1821FFDA2
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1821FFDA2:

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1821FFE13
            endif

		    local3.ReplaseLink()

		    INSN_1821FFE13:

		    .Dispose()

		    if (constant47 != 0)
                goto INSN_1821FFEB1
            endif

		    System.Boolean boolean5 = .Remove()

		    .RecalcCoordinate()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1821FFEA0:
		    throw new System.NullReferenceException()

		    INSN_1821FFEB1:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void UpdateMeshData(System.Boolean createTetra)

		this.CalcVertexIndex()
		System.Int32 1 = 1

		this.CalcUV(1) //(UvWrapMode wrapMode)

		this.CreateTriangleAndLine()

		this.CalcShareVertexWeight()

		this.AdjustTriangleNormal()

		this.CalcVertexNormalFromTriangle()

		if (createTetra != False)

		    this.CreateTetraMesh()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CalcVertexIndex()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		System.Int32 _size = shareVertexList._size

		if (local3 < _size)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = shareVertexList._items
		    T t = _items[local3]
		    t. = local3
		      = .

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        local2. = local3
		    endif
            
		    local3 += 1

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_1821FF8EE
            endif

		    if (local3 == 0)
                goto INSN_1821FF8D5
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1821FF8D5:
		    local3 += 1
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1821FF8EE:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CalcUV(MagicaReductionMesh.MeshData/UvWrapMode wrapMode)
		. = 18446744073709551614
		System.Int32 local2 = wrapMode.value__
		ulong local3 = 0
		ulong local4 = 0

		if (local2 == 1)

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = zero.z
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local3.
		    endif
            
		    local4 += 1

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_1821FF6EC
            endif

		    if (local4 == 0)
                goto INSN_1821FF45F
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1821FF45F:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1821FF66E
            endif
		      = local3.
		      = local3.

		    System.Single magnitude = .magnitude

		    .Normalize()

		    System.Single single2 = UnityEngine.Mathf.InverseLerp(-3.1415927410125732, 3.1415927410125732, local3) //(Single a, Single b, Single value)

		    System.Single single3 = UnityEngine.Mathf.Clamp01(single2) //(Single value)

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single4 = up.z
		      =  * .
		      =  * .
		      = single4 * .

		    System.Single single5 = UnityEngine.Mathf.InverseLerp(1, -1, 3.1415927410125732) //(Single a, Single b, Single value)

		    System.Single single6 = UnityEngine.Mathf.Clamp01(single5) //(Single value)
		    local3. = magnitude
		    local3. = magnitude

		    INSN_1821FF66E:

		    .Dispose()

		    if (constant51 != 0)
                goto INSN_1821FF6FD
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1821FF6EC:
		throw new System.NullReferenceException()

		INSN_1821FF6FD:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CreateTriangleAndLine()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict = this.triangleDict

		triangleDict.Clear()
		System.Collections.Generic.Dictionary`2<System.UInt32,MagicaReductionMesh.MeshData/Line> lineDict = this.lineDict

		lineDict.Clear()
		System.Collections.Generic.HashSet`1<System.UInt32> hashSet = new System.Collections.Generic.HashSet`1<System.UInt32>()

		hashSet..ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		          = local2.
		          = local2.

		        [instruction error - managed method being called is null]

		        System.Boolean boolean3 = hashSet.Add(local2) //(T item)
		    endif
            
		    local3 += 1

		    .Dispose()

		    if (constant82 != 0)
                goto INSN_1822032C3
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 128)
		        endif
                
		        local3 += 1
		        ulong local21 = 0

		        .Dispose()

		        if (local3 != 0)
                    goto INSN_1822032D8
                endif

		        if (local3 == 0)
                    goto INSN_18220262D
                endif
		        System.Int32 -1 = 4294967295

		        INSN_18220262D:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 == False)
                    goto INSN_182202903
                endif
		          = local2.

		        MagicaReductionMesh.MeshData/ShareVertex[] shareVertexArray = System.Linq.Enumerable.ToArray<MagicaReductionMesh.MeshData/ShareVertex>()
		        System.Int32 length = shareVertexArray.Length
		        System.Int32 local29 = length - 1

		        if (local21 >= local29)
                    goto INSN_1822028FC
                endif
		        MagicaReductionMesh.MeshData/ShareVertex shareVertex = shareVertexArray[local21]
		        System.Int32 1 = 1

		        while (1 < shareVertexArray.Length)
		            MagicaReductionMesh.MeshData/ShareVertex shareVertex2 = shareVertexArray[]
		            System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet = shareVertex.linkShareVertexSet

		            System.Boolean boolean5 = linkShareVertexSet.Contains(shareVertex2) //(T item)

		            if (boolean5 != False)
		                System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet2 = shareVertex2.linkShareVertexSet

		                System.Boolean boolean6 = linkShareVertexSet2.Contains(shareVertex) //(T item)

		                if (boolean6 != False)

		                    System.Single triangleArea = MagicaReductionMesh.MeshData/Triangle.GetTriangleArea(local2, shareVertex, shareVertex2) //(ShareVertex sv0, ShareVertex sv1, ShareVertex sv2)
		                    System.Int32 sindex = shareVertex2.sindex
		                    System.Int32 sindex2 = shareVertex.sindex
		                      = local2.

		                    System.UInt64 uInt64 = MagicaReductionMesh.Utility.PackTriple(local2, sindex2, sindex) //(Int32 v0, Int32 v1, Int32 v2)
		                    throw new System.NullReferenceException()

		                    if (local42 == 0)
		                        MagicaReductionMesh.MeshData/Triangle triangle = new MagicaReductionMesh.MeshData/Triangle()

		                        triangle..ctor()
		                        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = triangle.shareVertexList

		                        shareVertexList2.Add(local2) //(T item)
		                        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = triangle.shareVertexList

		                        shareVertexList3.Add(shareVertex) //(T item)
		                        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = triangle.shareVertexList

		                        shareVertexList4.Add(shareVertex2) //(T item)
		                        throw new System.NullReferenceException()
		                          = local2.

		                        [instruction error - managed method being called is null]
		                        System.Int32 sindex3 = shareVertex.sindex

		                        [instruction error - managed method being called is null]
		                          = local2.
		                        System.Int32 sindex4 = shareVertex2.sindex

		                        [instruction error - managed method being called is null]

		                        System.Boolean boolean7 = hashSet.Remove()

		                        System.Boolean boolean8 = hashSet.Remove()

		                        System.Boolean boolean9 = hashSet.Remove()
		                    endif
                            
		                     += 1
		                endwhile
                        
		                local21 += 1

		                INSN_1822028FC:

		                INSN_182202903:
		                local23 += 1
		                ulong local61 = 0

		                .Dispose()

		                if (local22 != 0)
                            goto INSN_182203348
                        endif

		                if (local23 == 0)
                            goto INSN_182202977
                        endif
		                System.Int32 local62 = local23 - 1

		                INSN_182202977:

		                System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square>> squareDict = .GetSquareDict()

		                System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator4 = .GetEnumerator()
		                System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator4.current

		                System.Boolean boolean10 = .MoveNext()

		                if (boolean10 == False)
                            goto INSN_182202D2C
                        endif
		                System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/Square> hashSet2 = new System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/Square>()

		                hashSet2..ctor()
		                  = local2.

		                if (local61 >= hashSet2)
                            goto INSN_182202B18
                        endif

		                System.Boolean boolean11 = hashSet2.Contains()

		                if (boolean11 != False)
                            goto INSN_182202B11
                        endif
		                System.Int32 1 = 1

		                while (1 < )

		                    System.Boolean boolean12 = hashSet2.Contains()

		                    if (boolean12 == False)
		                        System.Int32 _count = hashSet2._count

		                        System.Boolean boolean13 = hashSet2.Add()
		                    endif
                            
		                     += 1
		                endwhile
                        

		                INSN_182202B11:
		                local61 += 1

		                INSN_182202B18:

		                System.Collections.Generic.HashSet`1/Enumerator<T> enumerator5 = .GetEnumerator()

		                System.Boolean boolean14 = .MoveNext()

		                if (boolean14 == False)
                            goto INSN_182202CB1
                        endif

		                System.Boolean boolean15 = local2.Remove(local2) //(T item)
		                  = local2.

		                System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		                System.Boolean boolean16 = .MoveNext()

		                if (boolean16 == False)
                            goto INSN_182202C30
                        endif

		                System.UInt64 triangleHash = local2.GetTriangleHash()

		                .RemoveTriangle(triangleHash) //(UInt64 thash)

		                INSN_182202C30:
		                local62 += 1

		                .Dispose()

		                if (local61 != 0)
                            goto INSN_182203369
                        endif

		                if (local62 == 0)
                            goto INSN_182202B60
                        endif
		                System.Int32 local85 = local62 - 1
		                local62 = local85

		                if ( != 827)
                            goto INSN_182202B60
                        endif
		                local62 = local85

		                INSN_182202CB1:
		                local85 += 1

		                .Dispose()

		                if (local61 != 0)
                            goto INSN_182203383
                        endif

		                if (local85 != 0)
		                    System.Int32 local88 = local85 - 1
		                    local62 = local88

		                    if ( == 852)
		                        local85 = local88

		                        INSN_182202D2C:
		                        local62 = local85
		                        local88 += 1

		                        .Dispose()

		                        if (local61 != 0)
                                    goto INSN_182203398
                                endif

		                        if (local88 == 0)
                                    goto INSN_182202D97
                                endif
		                        System.Int32 local90 = local88 - 1
		                        local62 = local90
		                        if ( == 880) local88 = local90

		                        INSN_182202D97:

		                        System.Collections.Generic.HashSet`1/Enumerator<T> enumerator7 = .GetEnumerator()

		                        System.Boolean boolean17 = .MoveNext()

		                        if (boolean17 == False)
                                    goto INSN_182202EE3
                                endif
		                        throw new System.NullReferenceException()

		                        if (local94 != 0)
                                    goto INSN_182202DD0
                                endif

		                        MagicaReductionMesh.Utility.UnpackPair(local2, local3, local3) //(UInt32 pack, Int32& v0, Int32& v1)
		                        MagicaReductionMesh.MeshData/Line line = new MagicaReductionMesh.MeshData/Line()

		                        line..ctor()
		                        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList5 = line.shareVertexList

		                        shareVertexList5.Add()
		                        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList6 = line.shareVertexList

		                        shareVertexList6.Add()
		                        throw new System.NullReferenceException()

		                        INSN_182202EE3:
		                        local88 += 1
		                        ulong local103 = 0

		                        .Dispose()

		                        if (local61 != 0)
                                    goto INSN_1822033CD
                                endif

		                        if (local88 == 0)
                                    goto INSN_182202F45
                                endif
		                        System.Int32 local104 = local88 - 1
		                        local88 = local104
		                        if ( == 0x406) local88 = local104

		                        INSN_182202F45:

		                        System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = local104.Values

		                        System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator8 = .GetEnumerator()

		                        System.Boolean boolean18 = .MoveNext()

		                        if (boolean18 == False)
                                    goto INSN_182202FD0
                                endif
		                        local2. = local103
		                        local103 += 1

		                        INSN_182202FD0:
		                        local88 += 1

		                        .Dispose()

		                        if (local61 != 0)
                                    goto INSN_1822033DE
                                endif

		                        if (local88 == 0)
                                    goto INSN_182203031
                                endif
		                        System.Int32 local110 = local88 - 1
		                        local88 = local110
		                        if ( == 0x446) local88 = local110

		                        INSN_182203031:

		                        System.Collections.Generic.List`1/Enumerator<T> enumerator9 = .GetEnumerator()

		                        System.Boolean boolean19 = .MoveNext()

		                        if (boolean19 == False)
                                    goto INSN_1822030B1
                                endif
		                          = local2.

		                        .Clear()

		                        INSN_1822030B1:
		                        local88 += 1

		                        .Dispose()

		                        if (local61 != 0)
                                    goto INSN_1822033F4
                                endif

		                        if (local88 == 0)
                                    goto INSN_18220310F
                                endif
		                        System.Int32 local115 = local88 - 1
		                        local88 = local115
		                        if ( == 0x47E) local88 = local115

		                        INSN_18220310F:

		                        System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values2 = local115.Values

		                        System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator10 = .GetEnumerator()

		                        System.Boolean boolean20 = .MoveNext()

		                        if (boolean20 == False)
                                    goto INSN_18220326A
                                endif
		                          = local2.

		                        System.Collections.Generic.List`1/Enumerator<T> enumerator11 = .GetEnumerator()

		                        System.Boolean boolean21 = .MoveNext()

		                        if (boolean21 == False)
                                    goto INSN_182203206
                                endif
		                          = local2.

		                        System.Boolean boolean22 = .Add(local2) //(T item)

		                        INSN_182203206:
		                        local88 += 1

		                        .Dispose()

		                        if (local61 != 0)
                                    goto INSN_18220340A
                                endif

		                        if (local88 == 0)
                                    goto INSN_182203161
                                endif
		                        System.Int32 local125 = local88 - 1
		                        local88 = local125

		                        if ( != 0x4D7)
                                    goto INSN_182203161
                                endif
		                        local88 = local125

		                        INSN_18220326A:

		                        .Dispose()

		                        if (local61 != 0)
                                    goto INSN_18220341F
                                endif
		                        return
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_1822032C3:
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_1822032D8:
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_182203348:
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_182203369:
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_182203383:
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_182203398:

		                        INSN_1822033CD:
		                        throw new System.NullReferenceException()

		                        INSN_1822033DE:
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_1822033F4:
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_18220340A:
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_18220341F:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CalcShareVertexWeight()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    MagicaReductionMesh.ReductionMesh parent = this.parent
		    System.Single weightPow = this.weightPow
		    MagicaReductionMesh.ReductionMesh/ReductionWeightMode WeightMode = parent.<WeightMode>k__BackingField

		    local2.CalcBoneWeight(WeightMode, weightPow) //(ReductionWeightMode weightMode, Single weightPow)
		endif
        

		.Dispose()

		if (local12 != 0)
            goto INSN_1821FEED9
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1821FEED9:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void AdjustTriangleNormal()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.UInt64>> edgeToTriangleDict = this.GetEdgeToTriangleDict()
		System.Collections.Generic.List`1<System.UInt64> list = new System.Collections.Generic.List`1<System.UInt64>()

		list..ctor()
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict = this.triangleDict

		System.Collections.Generic.Dictionary`2/KeyCollection<System.UInt64,MagicaReductionMesh.MeshData/Triangle> keys = triangleDict.Keys

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    list.Add(local1) //(T item)
		endif
        
		local2 += 1
		ulong local12 = 0

		.Dispose()

		if (constant47 != 0)
            goto INSN_1821FDCA4
        endif

		if (local2 == 0)
            goto INSN_1821FD531
        endif
		System.Int32 -1 = 4294967295

		INSN_1821FD531:
		System.Collections.Generic.HashSet`1<System.UInt64> hashSet = new System.Collections.Generic.HashSet`1<System.UInt64>()

		hashSet..ctor()
		System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.UInt64>> list2 = new System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.UInt64>>()

		list2..ctor()

		if ( > 0)
		    System.Collections.Generic.List`1<System.UInt64> list3 = new System.Collections.Generic.List`1<System.UInt64>()

		    list3..ctor()
		    System.Collections.Generic.Queue`1<System.UInt64> queue = new System.Collections.Generic.Queue`1<System.UInt64>()

		    queue..ctor()

		    if ( <= 0)
		        ulong local19 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    endif
            
		    T[] _items = list._items
		    T local21 = _items[0]

		    queue.Enqueue()

		    if ( <= 0)
                goto INSN_1821FDAF3
            endif

		    System.UInt64 uInt64 = queue.Dequeue()

		    System.Boolean boolean2 = hashSet.Contains(uInt64) //(T item)

		    if (boolean2 == False)
		    endwhile
            
		    goto INSN_1821FDD67
            

		    list3.Add(uInt64) //(T item)

		    System.Boolean boolean3 = list.Remove(uInt64) //(T item)

		    System.Boolean boolean4 = hashSet.Add(uInt64) //(T item)

		    MagicaReductionMesh.MeshData/Triangle item = hashSet.Item

		    UnityEngine.Vector3 vector3 = .CalcTriangleNormal()
		    System.Single single = vector3.z

		    UnityEngine.Vector3 vector32 = .CalcTriangleTangent()

		    item.GetEdge(local2, local2, local2) //(UInt32& edge0, UInt32& edge1, UInt32& edge2)
		    System.UInt32[] local33 = new System.UInt32[3]
		    local33[0] = local2
		    local33[0] = local2
		    local33[1] = local2
		    ulong local34 = 0

		    if (local34 >= local33.Length)
                goto INSN_1821FDAEC
            endif
		    System.UInt32 uInt32 = local33[local34]

		    System.Collections.Generic.List`1<System.UInt64> item2 = edgeToTriangleDict.Item

		    if ( == 0)
                goto INSN_1821FDAE1
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_1821FD9F7
            endif

		    if (local1 == )
                goto INSN_1821FD885
            endif

		    System.Boolean boolean6 = hashSet.Contains(local1) //(T item)

		    if (boolean6 != False)
                goto INSN_1821FD885
            endif

		    MagicaReductionMesh.MeshData/Triangle item3 = hashSet.Item

		    System.Single single2 = .CalcTwoTriangleAngle(item, item3, uInt32) //(Triangle tri1, Triangle tri2, UInt32 edge)

		    UnityEngine.Vector3 vector33 = .CalcTriangleNormal()
		    System.Single single3 = vector33.z

		    System.Single single4 = UnityEngine.Vector3.Angle()

		    if (item3.flipLock != False)
                goto INSN_1821FD9A0
            endif

		    item3.Flip()

		    if (item3.flipLock != False)
                goto INSN_1821FD9A0
            endif
		    item3.flipLock = True

		    INSN_1821FD9A0:

		    System.Boolean boolean7 = .CheckTwoTriangleOpen(item, item3, uInt32) //(Triangle tri1, Triangle tri2, UInt32 edge)

		    if (boolean7 != False)
                goto INSN_1821FD9CF
            endif
		    local12 += 1

		    INSN_1821FD9CF:
		    local12 += 1

		    queue.Enqueue(local1) //(T item)

		    INSN_1821FD9F7:
		    local14 += 1

		    .Dispose()

		    if (uInt32 != 0)
                goto INSN_1821FDD04
            endif

		    if (local14 == 0)
                goto INSN_1821FDAE1
            endif
		    System.Int32 local53 = local14 - 1

		    INSN_1821FDAE1:
		    local34 += 1

		    INSN_1821FDAEC:

		    INSN_1821FDAF3:

		    if (local12 <= local12)
                goto INSN_1821FDC49
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean8 = .MoveNext()

		    if (boolean8 == False)
                goto INSN_1821FDBA4
            endif

		    MagicaReductionMesh.MeshData/Triangle item4 = .Item

		    item4.Flip()

		    UnityEngine.Vector3 vector34 = .CalcTriangleTangent()

		    INSN_1821FDBA4:
		    local53 += 1

		    .Dispose()

		    if (uInt32 != 0)
                goto INSN_1821FDD50
            endif

		    if (local53 == 0)
                goto INSN_1821FDC49
            endif
		    System.Int32 local64 = local53 - 1
		    local53 = local64
		    if ( == 594) local53 = local64

		    INSN_1821FDC49:

		    list2.Add(list3) //(T item)
		endwhile
        
		goto INSN_1821FDD73
        
		return
		throw new System.NullReferenceException()

		INSN_1821FDCA4:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Boolean CheckTwoTriangleOpen(MagicaReductionMesh.MeshData/Triangle tri1, MagicaReductionMesh.MeshData/Triangle tri2, System.UInt32 edge)

		[instruction error - managed method being called is null]

		MagicaReductionMesh.MeshData/ShareVertex nonEdgeVertex = tri2.GetNonEdgeVertex()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = shareVertexList._items
		T t = _items[edge]
		  = .

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Normalize(local10) //(Vector3 value)
		System.Single single = tri1.wnor.z
		  =  * .
		ulong local17 = 0
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Single CalcTwoTriangleAngle(MagicaReductionMesh.MeshData/Triangle tri1, MagicaReductionMesh.MeshData/Triangle tri2, System.UInt32 edge)

		[instruction error - managed method being called is null]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		MagicaReductionMesh.MeshData/ShareVertex nonEdgeVertex = tri1.GetNonEdgeVertex()

		MagicaReductionMesh.MeshData/ShareVertex nonEdgeVertex2 = tri2.GetNonEdgeVertex()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = shareVertexList2._items
		T t = _items[tri2]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		  = .
		ulong local17 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = shareVertexList3._items
		T t2 = _items2[shareVertexList2]
		  = .
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		ulong local22 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = shareVertexList4._items
		T t3 = _items3[shareVertexList2]
		  = .
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList5 = this.shareVertexList
		ulong local27 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items4 = shareVertexList5._items
		T t4 = _items4[shareVertexList2]
		  = .

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		System.Single single = UnityEngine.Vector3.Angle()
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.UInt64>> GetEdgeToTriangleDict()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.UInt64>> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.UInt64>>()

		dictionary..ctor()
		System.Collections.Generic.List`1<System.UInt32> list = new System.Collections.Generic.List`1<System.UInt32>()

		list..ctor()
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict = this.triangleDict

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    if ( <= 0)
		        ulong local11 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    endif
            
		      = local3.
		      = boolean.
		      = local2.

		    if ( > 1)
                goto INSN_1822040E5
            endif
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_1822040E5:
		      = local3.
		      = boolean.
		      = local12.
		      = local2.

		    if ( > 2)
                goto INSN_182204113
            endif
		    ulong local13 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_182204113:
		      = local2.
		      = boolean.
		      = local13.

		    list.Clear()

		    [instruction error - managed method being called is null]

		    list.Add(boolean) //(T item)

		    System.UInt32 uInt32 = MagicaReductionMesh.Utility.PackPair(local3, local2) //(Int32 v0, Int32 v1)

		    list.Add(uInt32) //(T item)

		    System.UInt32 uInt322 = MagicaReductionMesh.Utility.PackPair(local2, uInt32) //(Int32 v0, Int32 v1)
		    uInt32 = uInt322

		    list.Add(uInt32) //(T item)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_182204260
            endif
		    throw new System.NullReferenceException()

		    if (local22 != 0)
                goto INSN_18220422F
            endif
		    System.Collections.Generic.List`1<System.UInt64> list2 = new System.Collections.Generic.List`1<System.UInt64>()

		    list2..ctor()
		    throw new System.NullReferenceException()

		    INSN_18220422F:

		    System.Collections.Generic.List`1<System.UInt64> item = dictionary.Item

		    item.Add()

		    INSN_182204260:
		    local3 += 1

		    .Dispose()

		    if (local3 != 0)
                goto INSN_182204346
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 242)
		        endif
                

		        .Dispose()

		        if (local3 != 0)
                    goto INSN_182204379
                endif
		        return dictionary
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182204346:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182204379:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CalcVertexNormalFromTriangle()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    local2.CalcNormalTangentFromTriangle()
		endif
        

		.Dispose()

		if (local9 != 0)
            goto INSN_1821FFA21
        endif
		return
		throw new System.NullReferenceException()

		INSN_1821FFA21:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void RemoveTriangle(System.UInt64 thash)
		. = 18446744073709551614
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict = this.triangleDict
		throw new System.NullReferenceException()

		if (local5 != 0)
		    System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict2 = this.triangleDict

		    MagicaReductionMesh.MeshData/Triangle item = triangleDict2.Item
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = item.shareVertexList

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local2.

		        System.Boolean boolean2 = .Remove(item) //(T item)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_182206B89
            endif

		    System.Boolean boolean3 = .Remove()
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182206B89:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square>> GetSquareDict()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square>> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square>>()

		dictionary..ctor()

		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.UInt64>> edgeToTriangleDict = this.GetEdgeToTriangleDict()

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (local2 < boolean)
		        System.Int32 1 = 1
		        System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict = this.triangleDict

		        MagicaReductionMesh.MeshData/Triangle item = triangleDict.Item
		        System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> triangleDict2 = this.triangleDict

		        MagicaReductionMesh.MeshData/Triangle item2 = triangleDict2.Item

		        MagicaReductionMesh.MeshData/ShareVertex nonEdgeVertex = item.GetNonEdgeVertex(local2, local2) //(Int32 edgev0, Int32 edgev1)
		        System.Int32 sindex = nonEdgeVertex.sindex

		        MagicaReductionMesh.MeshData/ShareVertex nonEdgeVertex2 = item2.GetNonEdgeVertex(local2, local2) //(Int32 edgev0, Int32 edgev1)
		        System.Int32 sindex2 = nonEdgeVertex2.sindex

		        System.UInt64 uInt64 = MagicaReductionMesh.Utility.PackQuater(sindex, sindex2, local2, local2) //(Int32 v0, Int32 v1, Int32 v2, Int32 v3)
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		        sindex2 = sindex
		          = uInt64.
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList
		          = uInt64.
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		          = uInt64.
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		          = uInt64.
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList5 = this.shareVertexList
		          = uInt64.
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList6 = this.shareVertexList
		          = uInt64.

		        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		        System.Single single = vector3.z

		        UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		        System.Single single2 = vector32.z

		        System.Single single3 = UnityEngine.Vector3.Angle()
		        MagicaReductionMesh.MeshData/Square square = new MagicaReductionMesh.MeshData/Square()

		        square..ctor()
		        square.shash = uInt64
		        square.angle = single3
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Triangle> triangleList = square.triangleList

		        triangleList.Add(item) //(T item)
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Triangle> triangleList2 = square.triangleList

		        triangleList2.Add(item2) //(T item)
		        throw new System.NullReferenceException()

		        if (local44 == 0)
		            System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square>()

		            list..ctor()
		            throw new System.NullReferenceException()
		        endif
                

		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square> item3 = dictionary.Item

		        item3.Add(square) //(T item)
		         += 1
		    endwhile
            
		    goto INSN_18220654A
            
		     += 1

		    INSN_18220654A:
		    local2 += 1
		endif
        

		.Dispose()

		if (local50 != 0)
            goto INSN_182206637
        endif
		return dictionary
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182206637:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void RemoveOverlappingSquareTriangles()
		ulong local2 = 0
		ulong local3 = 0

		System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Square>> squareDict = this.GetSquareDict()

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean == False)

		    .Dispose()

		    if (local10 != 0)
                goto INSN_182206984
            endif
		    return

		    INSN_182206984:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CreateTetraMesh()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra> tetraList = this.tetraList

		tetraList.Clear()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		UnityEngine.Bounds bounds = .CalcBounding()

		[instruction error - managed method being called is null]
		  = bounds.

		[instruction error - managed method being called is null]
		  = bounds.

		System.Single single = UnityEngine.Mathf.Max()

		[instruction error - managed method being called is null]
		  = bounds.

		System.Single single2 = UnityEngine.Mathf.Max()
		single = single2
		System.Single local15 = single * 100
		MagicaReductionMesh.MeshData/ShareVertex shareVertex = new MagicaReductionMesh.MeshData/ShareVertex()

		shareVertex..ctor()
		MagicaReductionMesh.MeshData/ShareVertex shareVertex2 = new MagicaReductionMesh.MeshData/ShareVertex()

		shareVertex2..ctor()
		MagicaReductionMesh.MeshData/ShareVertex shareVertex3 = new MagicaReductionMesh.MeshData/ShareVertex()

		shareVertex3..ctor()
		MagicaReductionMesh.MeshData/ShareVertex shareVertex4 = new MagicaReductionMesh.MeshData/ShareVertex()

		shareVertex4..ctor()

		[instruction error - managed method being called is null]
		  = shareVertex4.
		shareVertex.wpos.z = shareVertex4

		[instruction error - managed method being called is null]
		  = shareVertex4.
		shareVertex2.wpos.z = shareVertex4

		[instruction error - managed method being called is null]
		  = shareVertex4.
		shareVertex3.wpos.z = shareVertex4

		[instruction error - managed method being called is null]
		  = shareVertex4.
		shareVertex4.wpos.z = shareVertex4
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList
		System.Int32 _size = shareVertexList2._size
		shareVertex.sindex = _size
		_size += 1
		shareVertex2.sindex = _size
		_size += 1
		System.Int32 local31 = _size + 1
		shareVertex3.sindex = _size
		shareVertex4.sindex = local31
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList

		shareVertexList3.Add(shareVertex) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList

		shareVertexList4.Add(shareVertex2) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList5 = this.shareVertexList

		shareVertexList5.Add(shareVertex3) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList6 = this.shareVertexList

		shareVertexList6.Add(shareVertex4) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra>()

		list..ctor()
		MagicaReductionMesh.MeshData/Tetra tetra = new MagicaReductionMesh.MeshData/Tetra()

		tetra..ctor(shareVertex, shareVertex2, shareVertex3, shareVertex4) //(ShareVertex a, ShareVertex b, ShareVertex c, ShareVertex d)

		tetra.CalcCircumcircle()

		list.Add(tetra) //(T item)
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Tetra> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Tetra>()

		dictionary..ctor()

		System.UInt64 tetraHash = tetra.GetTetraHash()
		throw new System.NullReferenceException()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList7 = this.shareVertexList
		System.Int32 _size2 = shareVertexList7._size

		if (local2 < local42)
		    ulong local45 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = shareVertexList7._items
		    T t = _items[local2]
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra> list2 = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra>()

		    list2..ctor()

		    if (local2 >= )
                goto INSN_182201B65
            endif

		    System.Boolean boolean = list2.ContainsPoint()

		    if (boolean == False)
		          = .

		        [instruction error - managed method being called is null]

		        if (boolean != False)
		            T[] _items2 = list2._items

		            if (_items2.Length <= 0)
		                ulong local53 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            endif
                    
		              = boolean.

		            if (_items2.Length > 1)
                        goto INSN_18220184F
                    endif
		            ulong local55 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items3 = list2._items

		            INSN_18220184F:
		              = boolean.

		            if (_items3.Length > 2)
                        goto INSN_182201873
                    endif
		            ulong local57 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_182201873:
		              = boolean.
		            MagicaReductionMesh.MeshData/Tetra tetra2 = new MagicaReductionMesh.MeshData/Tetra()

		            tetra2..ctor()
		            T[] _items4 = list2._items

		            if (_items4.Length > 0)
                        goto INSN_1822018D0
                    endif
		            ulong local60 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items5 = list2._items

		            INSN_1822018D0:
		            System.Single single3 = tetra2.circumCenter.z

		            if (_items5.Length > 2)
                        goto INSN_1822018FA
                    endif
		            ulong local63 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items6 = list2._items

		            INSN_1822018FA:
		              = single3.

		            if (_items6.Length > 3)
                        goto INSN_18220191E
                    endif
		            ulong local65 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_18220191E:
		              = single3.
		            MagicaReductionMesh.MeshData/Tetra tetra3 = new MagicaReductionMesh.MeshData/Tetra()

		            tetra3..ctor()
		            T[] _items7 = list2._items

		            if (_items7.Length > 0)
                        goto INSN_18220197B
                    endif
		            ulong local68 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items8 = list2._items

		            INSN_18220197B:
		            System.Single single4 = tetra3.circumCenter.z

		            if (_items8.Length > 3)
                        goto INSN_1822019A5
                    endif
		            ulong local71 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items9 = list2._items

		            INSN_1822019A5:
		              = single4.

		            if (_items9.Length > 1)
                        goto INSN_1822019C9
                    endif
		            ulong local73 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_1822019C9:
		              = single4.
		            MagicaReductionMesh.MeshData/Tetra tetra4 = new MagicaReductionMesh.MeshData/Tetra()

		            tetra4..ctor()
		            T[] _items10 = list2._items

		            if (_items10.Length > 1)
                        goto INSN_182201A26
                    endif
		            ulong local76 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items11 = list2._items

		            INSN_182201A26:
		            UnityEngine.Vector3 tetraCenter = tetra4.tetraCenter

		            if (_items11.Length > 2)
                        goto INSN_182201A50
                    endif
		            ulong local79 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items12 = list2._items

		            INSN_182201A50:
		              = tetraCenter.

		            if (_items12.Length > 3)
                        goto INSN_182201A74
                    endif
		            ulong local81 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            INSN_182201A74:
		              = tetraCenter.
		            MagicaReductionMesh.MeshData/Tetra tetra5 = new MagicaReductionMesh.MeshData/Tetra()

		            tetra5..ctor()

		            list2.Add(tetra2) //(T item)

		            list2.Add(tetra3) //(T item)

		            list2.Add(tetra4) //(T item)

		            list2.Add(tetra5) //(T item)

		            System.UInt64 tetraHash2 = list2.GetTetraHash()

		            System.Boolean boolean2 = dictionary.Remove(tetraHash2) //(TKey key)

		            list.RemoveAt(local2) //(Int32 index)
		        endwhile
                
		        goto INSN_182201FBE
                
		        local2 += 1

		        INSN_182201B65:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_182201C7F
                endif

		        System.UInt64 tetraHash3 = local1.GetTetraHash()
		        throw new System.NullReferenceException()

		        if (local91 == 0)
                    goto INSN_182201C40
                endif

		        MagicaReductionMesh.MeshData/Tetra item = dictionary.Item

		        System.Boolean boolean4 = dictionary.Remove(tetraHash3) //(TKey key)

		        System.Boolean boolean5 = list.Remove(item) //(T item)

		        INSN_182201C40:

		        item.CalcCircumcircle()
		        throw new System.NullReferenceException()

		        list.Add(item) //(T item)

		        INSN_182201C7F:
		        local1 += 1

		        .Dispose()

		        if (local1 != 0)
                    goto INSN_182201FAD
                endif

		        if (local1 == 0)
                    goto INSN_182201D4C
                endif
		        System.Int32 -1 = 4294967295

		        INSN_182201D4C:
		        local2 += 1
		    endif
            
		    System.Int64 local101 = 32
		    System.Int32 _size3 = list._size

		    if (local2 >= _size3)
                goto INSN_182201E21
            endif
		    ulong local103 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean boolean6 = local2.ContainsPoint(shareVertex, shareVertex2, shareVertex3, shareVertex4) //(ShareVertex p1, ShareVertex p2, ShareVertex p3, ShareVertex p4)

		    if (boolean6 != False)
                goto INSN_182201DE4
            endif
		    local2 += 1
		    local101 += 8

		    INSN_182201DE4:

		    System.UInt64 tetraHash4 = local2.GetTetraHash()

		    System.Boolean boolean7 = dictionary.Remove(tetraHash4) //(TKey key)

		    list.RemoveAt(local2) //(Int32 index)

		    INSN_182201E21:

		    System.Boolean boolean8 = local2.Remove(shareVertex) //(T item)

		    System.Boolean boolean9 = local2.Remove(shareVertex2) //(T item)

		    System.Boolean boolean10 = local2.Remove(shareVertex3) //(T item)

		    System.Boolean boolean11 = local2.Remove(shareVertex4) //(T item)
		    System.Int32 _size4 = list._size

		    if (local2 >= _size4)
                goto INSN_182201EFC
            endif
		    ulong local114 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items13 = list._items
		     local116 = _items13[local101]

		    System.Boolean boolean12 = local116.Verification()

		    if (boolean12 == False)
                goto INSN_182201EE8
            endif
		    local2 += 1
		    local101 += 8

		    INSN_182201EE8:

		    list.RemoveAt(local2) //(Int32 index)

		    INSN_182201EFC:
		    list. = list
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	UnityEngine.Bounds CalcBounding()
		. = 18446744073709551614
		ulong local1 = 0

		if ( <= local1)
		    ulong local3 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		  = local1.

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single = one.z

		..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1821FDF59
        endif
		  = local1.

		.Encapsulate()

		INSN_1821FDF59:

		.Dispose()

		if (local12 != 0)
            goto INSN_1821FDFCD
        endif
		return constant25
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1821FDFCD:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	MagicaReductionMesh.FinalData GetFinalData(UnityEngine.Transform root)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Implicit(root) //(Object exists)

		UnityEngine.Debug.Assert(boolean) //(Boolean condition)
		MagicaReductionMesh.FinalData finalData = new MagicaReductionMesh.FinalData()

		finalData..ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		System.Int64 local10 = 32

		while (local3 < )
		    ulong local11 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = shareVertexList._items
		     local13 = _items[local10]
		      = .

		    UnityEngine.Vector3 vector3 = .InverseTransformPoint()
		    System.Single single = vector3.z
		      = .

		    UnityEngine.Vector3 vector32 = .InverseTransformDirection()
		    System.Single single2 = vector32.z

		    UnityEngine.Vector3 normalized = .normalized
		    System.Single single3 = normalized.z
		      = .

		    UnityEngine.Vector3 vector33 = .InverseTransformDirection()
		    System.Single single4 = vector33.z

		    UnityEngine.Vector3 normalized2 = .normalized
		    System.Single single5 = normalized2.z

		    UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()
		      = .
		    System.Collections.Generic.List`1<UnityEngine.Vector3> vertices = finalData.vertices

		    vertices.Add()
		    System.Collections.Generic.List`1<UnityEngine.Vector3> normals = finalData.normals

		    normals.Add()
		    System.Collections.Generic.List`1<UnityEngine.Vector4> tangents = finalData.tangents

		    tangents.Add()
		    System.Collections.Generic.List`1<UnityEngine.Vector2> list = finalData.uvs
		      = .
		      = .

		    list.Add()
		    System.Collections.Generic.List`1<System.Int32> vertexToTriangleCountList = finalData.vertexToTriangleCountList
		    ulong local40 = 0

		    vertexToTriangleCountList.Add(local40) //(T item)
		    System.Collections.Generic.List`1<System.Int32> vertexToTriangleStartList = finalData.vertexToTriangleStartList
		    ulong local42 = 0

		    vertexToTriangleStartList.Add(local42) //(T item)

		    UnityEngine.Matrix4x4 matrix4x4 = .CalcWorldToLocalMatrix()
		    local3 += 1
		    local10 += 8
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList
		endwhile
        

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_182204B0F
        endif
		System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights = finalData.boneWeights

		UnityEngine.BoneWeight boneWeight = .GetBoneWeight()
		System.Int32 m_BoneIndex0 = boneWeight.m_BoneIndex0

		boneWeights.Add()

		INSN_182204B0F:
		local3 += 1

		.Dispose()

		if (local31 != 0)
            goto INSN_182205BE1
        endif

		if (local3 == 0)
            goto INSN_182204B72
        endif
		System.Int32 -1 = 4294967295

		INSN_182204B72:
		System.Collections.Generic.List`1<UnityEngine.Transform> list2 = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list2..ctor(boneWeights) //(IEnumerable`1 collection)
		finalData.bones = list2

		UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		System.Single single6 = localToWorldMatrix.m01
		System.Single single7 = localToWorldMatrix.m02
		System.Single single8 = localToWorldMatrix.m03
		System.Collections.Generic.List`1<UnityEngine.Transform> bones = finalData.bones

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_182204DDA
        endif

		System.Boolean boolean4 = UnityEngine.Object.op_Implicit(local2) //(Object exists)

		if (boolean4 != False)
            goto INSN_182204CF8
        endif
		System.Collections.Generic.List`1<UnityEngine.Matrix4x4> bindPoses = finalData.bindPoses

		UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity
		System.Single single9 = identity.m01
		System.Single single10 = identity.m02
		System.Single single11 = identity.m03

		bindPoses.Add()

		INSN_182204CF8:

		UnityEngine.Matrix4x4 worldToLocalMatrix = .worldToLocalMatrix
		System.Single single12 = worldToLocalMatrix.m01
		System.Single single13 = worldToLocalMatrix.m02
		System.Single single14 = worldToLocalMatrix.m03

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.op_Multiply()
		System.Collections.Generic.List`1<UnityEngine.Matrix4x4> bindPoses2 = finalData.bindPoses
		System.Single single15 = matrix4x42.m01
		System.Single single16 = matrix4x42.m02
		System.Single single17 = matrix4x42.m03

		bindPoses2.Add()

		INSN_182204DDA:
		local55 += 1

		.Dispose()

		if (local31 != 0)
            goto INSN_182205BFC
        endif

		if (local55 == 0)
            goto INSN_182204E65
        endif
		System.Int32 local93 = local55 - 1

		INSN_182204E65:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_182204FC5
        endif
		  = local2.
		  = local2.
		  = local2.
		  = local2.

		UnityEngine.Matrix4x4 matrix4x43 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single single18 = matrix4x43.m01
		System.Single single19 = matrix4x43.m02
		System.Single single20 = matrix4x43.m03
		local2. = constant171
		System.Single single21 = matrix4x43.m01
		local2. = single21
		System.Single single22 = matrix4x43.m02
		local2. = single22
		System.Single single23 = matrix4x43.m03
		local2. = single23
		System.Collections.Generic.List`1<UnityEngine.Matrix4x4> vertexBindPoses = finalData.vertexBindPoses

		vertexBindPoses.Add()

		INSN_182204FC5:
		local93 += 1
		ulong local110 = 0

		.Dispose()

		if (local31 != 0)
            goto INSN_182205C17
        endif

		if (local93 == 0)
            goto INSN_182205033
        endif
		System.Int32 local111 = local93 - 1
		local93 = local111
		if ( == 511) local93 = local111

		INSN_182205033:

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = local111.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator4 = .GetEnumerator()

		System.Boolean boolean6 = .MoveNext()

		if (boolean6 == False)
            goto INSN_18220510E
        endif

		while (local110 < 3)
		      = local2.
		    System.Collections.Generic.List`1<System.Int32> triangles = finalData.triangles
		      = boolean6.

		    triangles.Add(local110) //(T item)
		    local110 += 1
		endwhile
        
		goto INSN_182205090
        
		local93 += 1
		ulong local118 = 0

		.Dispose()

		if (local31 != 0)
            goto INSN_182205C3C
        endif

		if (local93 == 0)
            goto INSN_182205174
        endif
		System.Int32 local119 = local93 - 1
		local93 = local119
		if ( == 615) local93 = local119

		INSN_182205174:
		  = local93.

		if (local118 >= local93)
            goto INSN_18220535B
        endif
		ulong local120 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local93.
		  = local93.
		  = local118.

		if (Add == 0)
            goto INSN_182205354
        endif
		System.Collections.Generic.List`1<System.Int32> vertexToTriangleCountList2 = finalData.vertexToTriangleCountList

		vertexToTriangleCountList2.set_Item()
		System.Collections.Generic.List`1<System.Int32> vertexToTriangleStartList2 = finalData.vertexToTriangleStartList
		System.Collections.Generic.List`1<System.Int32> vertexToTriangleIndexList = finalData.vertexToTriangleIndexList
		System.Int32 _size = vertexToTriangleIndexList._size

		vertexToTriangleStartList2.set_Item(local118, _size) //(Int32 index, T value)
		  = local93.

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator5 = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_1822052EA
        endif
		System.Collections.Generic.List`1<System.Int32> vertexToTriangleIndexList2 = finalData.vertexToTriangleIndexList
		  = local2.

		vertexToTriangleIndexList2.Add()

		INSN_1822052EA:
		local93 += 1

		.Dispose()

		if (local31 != 0)
            goto INSN_182205C52
        endif

		if (local93 == 0)
            goto INSN_182205354
        endif
		System.Int32 local130 = local93 - 1
		local93 = local130
		if ( == 769) local93 = local130

		INSN_182205354:
		local118 += 1

		INSN_18220535B:

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values2 = local130.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator6 = .GetEnumerator()

		System.Boolean boolean8 = .MoveNext()

		if (boolean8 == False)
            goto INSN_182205430
        endif
		ulong local135 = 0

		while (local135 < 2)
		    System.Collections.Generic.List`1<System.Int32> lines = finalData.lines
		      = local2.
		      = boolean8.

		    lines.Add(local135) //(T item)
		    local135 += 1
		endwhile
        
		goto INSN_1822053B0
        
		local93 += 1
		ulong local139 = 0

		.Dispose()

		if (local31 != 0)
            goto INSN_182205CAD
        endif

		if (local93 == 0)
            goto INSN_1822054A1
        endif
		System.Int32 local140 = local93 - 1
		local93 = local140
		if ( == 888) local93 = local140

		INSN_1822054A1:

		System.Collections.Generic.List`1/Enumerator<T> enumerator7 = .GetEnumerator()

		System.Boolean boolean9 = .MoveNext()

		if (boolean9 == False)
            goto INSN_182205597
        endif

		while (local139 < 4)
		      = local2.
		    System.Collections.Generic.List`1<System.Int32> tetras = finalData.tetras
		      = boolean9.

		    tetras.Add(local139) //(T item)
		    local139 += 1
		endwhile
        
		System.Collections.Generic.List`1<System.Single> tetraSizes = finalData.tetraSizes
		  = local2.

		tetraSizes.Add(local139) //(T item)

		INSN_182205597:
		local93 += 1

		.Dispose()

		if (local31 != 0)
            goto INSN_182205CE1
        endif

		if (local93 == 0)
            goto INSN_182205602
        endif
		System.Int32 local147 = local93 - 1
		local93 = local147
		if ( == 1005) local93 = local147

		INSN_182205602:
		ulong local148 = 0
		ulong local149 = 0

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values3 = local147.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator8 = .GetEnumerator()

		System.Boolean boolean10 = .MoveNext()

		if (boolean10 == False)
            goto INSN_1822058B8
        endif
		  = local2.

		if ( > 0)
            goto INSN_1822056B8
        endif
		ulong local154 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1822056B8:
		  = local93.
		  = boolean10.
		  = local154.
		  = local2.

		if ( > 1)
            goto INSN_1822056F4
        endif
		ulong local156 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1822056F4:
		  = local93.
		  = boolean10.
		  = local156.



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CreateOriginalMeshInfo(MagicaReductionMesh.FinalData final, UnityEngine.Transform root, System.Single weightLength)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		MagicaReductionMesh.MeshData/<>c__DisplayClass65_0 enumeratorInstance = new MagicaReductionMesh.MeshData/<>c__DisplayClass65_0()

		enumeratorInstance..ctor()
		enumeratorInstance.weightLength = weightLength
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo> meshInfoList = this.meshInfoList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    MagicaReductionMesh.FinalData/MeshInfo meshInfo = new MagicaReductionMesh.FinalData/MeshInfo()
		    ulong local14 = 0

		    meshInfo..ctor()
		      = local4.
		    meshInfo.mesh = local14
		      = local4.
		    meshInfo.meshIndex = meshInfo
		      = local4.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		          = local4.

		        UnityEngine.Vector3 vector3 = .InverseTransformPoint()
		        System.Single single = vector3.z
		          = local4.

		        UnityEngine.Vector3 vector32 = .InverseTransformDirection()
		        System.Single single2 = vector32.z

		        UnityEngine.Vector3 normalized = .normalized
		        System.Single single3 = normalized.z
		          = local4.

		        UnityEngine.Vector3 vector33 = .InverseTransformDirection()
		        System.Single single4 = vector33.z

		        UnityEngine.Vector3 normalized2 = .normalized
		        System.Single single5 = normalized2.z

		        UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()
		          = local4.
		        System.Collections.Generic.List`1<UnityEngine.Vector3> vertices = meshInfo.vertices

		        vertices.Add()
		        System.Collections.Generic.List`1<UnityEngine.Vector3> normals = meshInfo.normals

		        normals.Add()
		        System.Collections.Generic.List`1<UnityEngine.Vector4> tangents = meshInfo.tangents

		        tangents.Add()
		        System.Collections.Generic.List`1<System.Int32> parents = meshInfo.parents
		          = local4.

		        parents.Add()
		        System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights = meshInfo.boneWeights
		        ulong local43 = 0

		        boneWeights.Add(local43) //(T item)
		    endif
            
		    local6 += 1

		    .Dispose()

		    if (local5 != 0)
                goto INSN_182200F29
            endif

		    if (local6 == 0)
                goto INSN_18220063A
            endif
		    System.Int32 -1 = 4294967295

		    INSN_18220063A:

		    .Add(meshInfo) //(T item)
		endif
        
		local6 += 1

		.Dispose()

		if (local5 != 0)
            goto INSN_182200F4D
        endif

		if (local6 == 0)
            goto INSN_1822006D2
        endif
		System.Int32 -1 = 4294967295

		INSN_1822006D2:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		ulong local50 = 0

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_182200EA5
        endif
		MagicaReductionMesh.MeshData/<>c__DisplayClass65_1 enumeratorInstance2 = new MagicaReductionMesh.MeshData/<>c__DisplayClass65_1()

		enumeratorInstance2..ctor()
		enumeratorInstance2.CS$<>8__locals1 = enumeratorInstance
		enumeratorInstance2.vt = local4
		MagicaReductionMesh.MeshData/Vertex vertex = enumeratorInstance2.vt
		System.Int32 parentIndex = vertex.parentIndex
		ulong local56 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		MagicaReductionMesh.MeshData/Vertex vertex2 = enumeratorInstance2.vt
		MagicaReductionMesh.MeshData/<>c__DisplayClass65_0 cS$<>8__locals1 = enumeratorInstance2.CS$<>8__locals1
		System.Single single6 = vertex2.wpos.z

		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> list = .SearchNearPointList()
		System.Int32 _size = list._size
		System.Boolean local65 = _size > 0

		UnityEngine.Debug.Assert(local65) //(Boolean condition)
		System.Predicate`1<MagicaReductionMesh.MeshData/ShareVertex> predicate = new System.Predicate`1<MagicaReductionMesh.MeshData/ShareVertex>()

		predicate..ctor(enumeratorInstance2, {'<CreateOriginalMeshInfo>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> list2 = list.FindAll(predicate) //(Predicate`1 match)
		System.Boolean local69 =  > 0
		ulong local70 = 0

		UnityEngine.Debug.Assert(local69) //(Boolean condition)
		System.Int32 _size2 = list2._size

		if (_size2 <= local70)
            goto INSN_1822008E6
        endif
		_size2 -= local70

		list2.RemoveRange(local70, _size2) //(Int32 index, Int32 count)

		INSN_1822008E6:
		MagicaReductionMesh.MeshData/<>c__DisplayClass65_0 cS$<>8__locals12 = enumeratorInstance2.CS$<>8__locals1
		System.Single weightLength = cS$<>8__locals12.weightLength
		System.Collections.Generic.List`1<System.Single> list3 = new System.Collections.Generic.List`1<System.Single>()

		list3..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_182200A33
        endif

		if (weightLength <= local50)
            goto INSN_182200A13
        endif
		MagicaReductionMesh.MeshData/Vertex vertex3 = enumeratorInstance2.vt
		  = local4.
		System.Single single7 = vertex3.wpos.z

		System.Single single8 = UnityEngine.Vector3.Distance()
		ulong local82 = 0

		System.Single single9 = UnityEngine.Mathf.Clamp01(1) //(Single value)

		INSN_182200A13:
		single8 = single9

		list3.Add(local82) //(T item)

		INSN_182200A33:
		local47 += 1
		ulong local85 = 0

		.Dispose()

		if (local5 != 0)
            goto INSN_182200F6D
        endif

		if (local47 == 0)
            goto INSN_182200AB5
        endif
		System.Int32 local86 = local47 - 1

		INSN_182200AB5:

		System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_182200B2C
        endif

		INSN_182200B2C:
		local86 += 1
		ulong local91 = 0

		.Dispose()

		if (local5 != 0)
            goto INSN_182200F77
        endif

		if (local86 == 0)
            goto INSN_182200BBA
        endif
		System.Int32 local92 = local86 - 1
		local86 = local92
		if ( == 741) local86 = local92

		INSN_182200BBA:
		ulong local93 = 0

		if (local93 < )

		    list3.set_Item()
		    local93 += 1
		endwhile
        
		goto INSN_182200FE5
        
		ulong local94 = 0
		ulong local95 = 0

		if (local95 < )

		    if (local95 != 0)

		        if (local95 != 0)

		            if (local95 != 0)

		                if (local95 == 1)
		                      = local94.

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                else
		                      = local94.

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                else
		                      = local94.

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                else
		                      = local94.

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                endif
                        

		                if (local95 >= 4)
                            goto INSN_182200DF7
                        endif
		            endif
                    

		            if (constant168 <= local91)
                        goto INSN_182200DF7
                    endif
		            MagicaReductionMesh.MeshData/Vertex vertex4 = enumeratorInstance2.vt
		            System.Int32 vertexIndex = vertex4.vertexIndex
		              = local94.

		            .AddVertexToMeshIndexData()

		            INSN_182200DF7:
		            local95 += 1
		        endwhile
                
		        goto INSN_182200FE0
                
		        MagicaReductionMesh.MeshData/Vertex vertex5 = enumeratorInstance2.vt
		        System.Single single10 = vertex5.wtan.z
		        MagicaReductionMesh.MeshData/Vertex vertex6 = enumeratorInstance2.vt
		        System.Int32 vertexIndex2 = vertex6.vertexIndex

		        single10.set_Item(vertexIndex2, local94) //(Int32 index, T value)

		        INSN_182200EA5:

		        .Dispose()

		        if (local5 != 0)
                    goto INSN_182201018
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182200F29:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182200F4D:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182200F6D:

		        INSN_182200F77:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182200FE0:
		        throw new System.NullReferenceException()

		        INSN_182200FE5:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182201018:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void AddVertexToMeshIndexData(MagicaReductionMesh.FinalData final, System.Int32 sindex, System.Int32 meshIndex, System.Int32 meshVertexIndex)
		System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshIndexData> vertexToMeshIndexList = final.vertexToMeshIndexList
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = vertexToMeshIndexList._items
		T t = _items[sindex]
		  = .

		[instruction error - managed method being called is null]

		vertexToMeshIndexList.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> SearchNearPointList(UnityEngine.Vector3 basePos, MagicaReductionMesh.MeshData/ShareVertex sv, System.Single weightLength, System.Int32 maxCount)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		MagicaReductionMesh.MeshData/LinkInfo linkInfo = new MagicaReductionMesh.MeshData/LinkInfo()

		linkInfo..ctor()
		linkInfo.sv = sv
		linkInfo.length = local6
		System.Collections.Generic.Stack`1<MagicaReductionMesh.MeshData/LinkInfo> stack = new System.Collections.Generic.Stack`1<MagicaReductionMesh.MeshData/LinkInfo>()

		stack..ctor()

		stack.Push(linkInfo) //(T item)
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> hashSet = new System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex>()

		hashSet..ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/VertexLengthInfo> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/VertexLengthInfo>()

		list..ctor()

		if ( <= 0)
            goto INSN_182207145
        endif

		MagicaReductionMesh.MeshData/LinkInfo linkInfo2 = stack.Pop()
		MagicaReductionMesh.MeshData/ShareVertex shareVertex = linkInfo2.sv

		System.Boolean boolean = hashSet.Contains(shareVertex) //(T item)

		if (boolean == False)
		endwhile
        
		goto INSN_18220730B
        
		MagicaReductionMesh.MeshData/VertexLengthInfo vertexLengthInfo = new MagicaReductionMesh.MeshData/VertexLengthInfo()

		vertexLengthInfo..ctor()
		MagicaReductionMesh.MeshData/ShareVertex shareVertex2 = linkInfo2.sv
		vertexLengthInfo.sv = shareVertex2
		MagicaReductionMesh.MeshData/ShareVertex shareVertex3 = linkInfo2.sv
		System.Single single = shareVertex3.wpos.z
		System.Single single2 = basePos.z

		System.Single single3 = UnityEngine.Vector3.Distance()
		vertexLengthInfo.length = single3

		list.Add(vertexLengthInfo) //(T item)
		MagicaReductionMesh.MeshData/ShareVertex shareVertex4 = linkInfo2.sv

		System.Boolean boolean2 = hashSet.Add(shareVertex4) //(T item)

		if (linkInfo2.count < 2)
		    MagicaReductionMesh.MeshData/ShareVertex shareVertex5 = linkInfo2.sv
		    System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet = shareVertex5.linkShareVertexSet

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_18220708F
            endif

		    System.Boolean boolean4 = hashSet.Contains(local5) //(T item)

		    if (boolean4 != False)
                goto INSN_182206F90
            endif
		      = local5.
		    System.Single single4 = basePos.z

		    System.Single single5 = UnityEngine.Vector3.Distance()

		    if (single5 > weightLength)
                goto INSN_182206F90
            endif
		    MagicaReductionMesh.MeshData/LinkInfo linkInfo3 = new MagicaReductionMesh.MeshData/LinkInfo()

		    linkInfo3..ctor()
		    linkInfo3.sv = local5
		    linkInfo3.length = single5
		    System.Int32 count = linkInfo2.count
		    count += 1
		    linkInfo3.count = count

		    stack.Push(linkInfo3) //(T item)

		    INSN_18220708F:
		    local6 += 1
		    ulong local38 = 0

		    .Dispose()

		    if (local6 != 0)
                goto INSN_1822072C4
            endif

		    if (local6 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 294)

		            INSN_182207145:
		            System.Comparison`1<MagicaReductionMesh.MeshData/VertexLengthInfo> <>9__69_0 = MagicaReductionMesh.MeshData/<>c.<>9__69_0

		            if (<>9__69_0 != 0)
                        goto INSN_1822071E6
                    endif
		            MagicaReductionMesh.MeshData/<>c <>c = MagicaReductionMesh.MeshData/<>c.<>9
		            System.Comparison`1<MagicaReductionMesh.MeshData/VertexLengthInfo> comparison = new System.Comparison`1<MagicaReductionMesh.MeshData/VertexLengthInfo>()

		            comparison..ctor(<>c, {'<SearchNearPointList>b__69_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            MagicaReductionMesh.MeshData/<>c.<>9 = comparison

		            INSN_1822071E6:

		            list.Sort(comparison) //(Comparison`1 comparison)
		            System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> list2 = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex>()

		            list2..ctor()
		            System.Int64 local44 = 32
		            System.Int32 _size = list._size

		            if (local38 >= _size)
                        goto INSN_182207282
                    endif

		            if (local38 >= constant108)
                        goto INSN_182207282
                    endif
		            ulong local46 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = list._items
		             local48 = _items[local44]
		              = .

		            list2.Add()
		            local38 += 1
		            local44 += 8

		            INSN_182207282:
		            return list2
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1822072C4:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void CalcMeshWorldPositionNormalTangent(System.Boolean isSkinning, UnityEngine.Mesh mesh, System.Collections.Generic.List`1<UnityEngine.Transform> bones, UnityEngine.Matrix4x4[] bindPoseList, UnityEngine.BoneWeight[] boneWeightList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector4>& wtanList)
		ulong local9 = 0
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		list. = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		list2. = list2
		System.Collections.Generic.List`1<UnityEngine.Vector4> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector4>()

		list3..ctor()
		list3. = list3
		ulong local14 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(mesh, local14) //(Object x, Object y)

		if (boolean == False)

		    System.Int32 vertexCount = mesh.vertexCount

		    UnityEngine.Vector3[] vertices = mesh.vertices

		    UnityEngine.Vector3[] normals = mesh.normals

		    UnityEngine.Vector4[] tangents = mesh.tangents

		    if (normals == 0)
		    else
		        ulong local24 = 0
		    endif
            

		    if (tangents != 0)
                goto INSN_1821FE226
            endif

		    INSN_1821FE226:
		    ulong local25 = 0

		    if (isSkinning == False)
                goto INSN_1821FE997
            endif
		    System.Int64 local26 = 4
		    System.Single[] local27 = new System.Single[4]
		    System.Int64 local28 = 4
		    System.Int32[] local29 = new System.Int32[4]
		    ulong local30 = 0

		    if (vertexCount <= 0)
                goto INSN_1821FE94F
            endif
		    ulong local31 = 0

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = zero.z

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single2 = zero2.z

		    UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		    System.Single single3 = zero3.z
		    System.Int32 1 = 1
		     += Int32[]

		    [instruction error - managed method being called is null]
		    local27[0] = 

		    [instruction error - managed method being called is null]
		    local27[0] = 

		    [instruction error - managed method being called is null]
		    local27[1] = 

		    [instruction error - managed method being called is null]
		    local27[1] = 

		    [instruction error - managed method being called is null]
		    local29[0] = local30

		    [instruction error - managed method being called is null]
		    local29[0] = local30

		    [instruction error - managed method being called is null]
		    local29[1] = local30

		    System.Int32 boneIndex3 = .boneIndex3
		    local29[1] = boneIndex3
		    ulong local50 = 0
		    System.Single single4 = local27[local50]

		    if (single4 <= local31)
                goto INSN_1821FE841
            endif
		    System.Int32 int32 = local29[local50]
		    System.Int32 0 = 0
		    local50 += 32
		    int32 += local50

		    UnityEngine.Transform item = local50.Item
		      = item.
		      = item.

		    UnityEngine.Transform item2 = local50.Item
		      = item2.

		    UnityEngine.Transform item3 = local50.Item
		      = item3.
		      = item3.

		    UnityEngine.Transform item4 = local50.Item
		      = item4.

		    UnityEngine.Vector3 normalized = local50.normalized
		    System.Single single5 = normalized.z

		    if ( == 0)
                goto INSN_1821FE839
            endif
		    single5 += 2
		    single5 += single5

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector4.op_Implicit(local50) //(Vector4 v)

		    UnityEngine.Vector3 vector32 = local50.MultiplyVector(local9) //(Vector3 vector)
		    System.Single single6 = vector32.z

		    UnityEngine.Vector3 vector33 = single6.TransformVector(local9) //(Vector3 vector)
		    System.Single single7 = vector33.z

		    UnityEngine.Vector3 normalized2 = single6.normalized
		    System.Single single8 = normalized2.z

		    INSN_1821FE839:

		    INSN_1821FE841:
		    local50 += 1

		    .Add(item2) //(T item)

		    .Add(single5) //(T item)

		    if ( == 0)
                goto INSN_1821FE943
            endif
		    ulong local77 = 0
		    local77 += local77

		    [instruction error - managed method being called is null]

		    .Add(single5) //(T item)

		    INSN_1821FE943:
		    local30 += 1

		    INSN_1821FE94F:
		endif
        
		return

		INSN_1821FE997:

		if ( > 0)
            goto INSN_1821FE9AE
        endif
		ulong local79 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1821FE9AE:
		T[] _items = bones._items
		ulong local81 = 0
		T local82 = _items[0]

		if ( <= local81)
            goto INSN_1821FE94F
        endif
		System.Int32 0 = 0

		UnityEngine.Vector3 vector34 = local79.TransformPoint()
		System.Single single9 = vector34.z

		.Add(local82) //(T item)

		.Add()
		ulong local87 = 0
		  = single9.

		.Normalize()

		.Add(local87) //(T item)

		if ( != 0)
		    System.Int32 2 = 2
		     += 2

		    UnityEngine.Vector3 vector35 = UnityEngine.Vector4.op_Implicit()

		    UnityEngine.Vector3 vector36 = .TransformDirection()
		    ulong local93 = 0
		    System.Single single10 = vector36.z

		    .Normalize()
		    ulong local95 = 0
		    local81 += local81

		    [instruction error - managed method being called is null]

		    .Add(local93) //(T item)
		endif
        
		local81 += 1
		endwhile
    
		goto INSN_1821FEBDE
    

		INSN_1821FEBDE:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex>()

		list..ctor()
		this.originalVertexList = list
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo> list2 = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/MeshInfo>()

		list2..ctor()
		this.meshInfoList = list2
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> list3 = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex>()

		list3..ctor()
		this.shareVertexList = list3
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt64,MagicaReductionMesh.MeshData/Triangle>()

		dictionary..ctor()
		this.triangleDict = dictionary
		System.Collections.Generic.Dictionary`2<System.UInt32,MagicaReductionMesh.MeshData/Line> dictionary2 = new System.Collections.Generic.Dictionary`2<System.UInt32,MagicaReductionMesh.MeshData/Line>()

		dictionary2..ctor()
		this.lineDict = dictionary2
		System.Collections.Generic.List`1<UnityEngine.Transform> list4 = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list4..ctor()
		this.boneList = list4
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra> list5 = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Tetra>()

		list5..ctor()
		this.tetraList = list5
		this.weightPow = 1.5
		this.maxWeightCount = 4
		this.sameSurfaceAngle = 80
		this.removeSameTrianglePair = True
		this.removeSameTrianglePairAngle = 10

		base..ctor()
		return


