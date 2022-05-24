Type: PolygonLinkReduction


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Void .ctor(System.Single length)
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point>()

		list..ctor()
		this.pointList = list
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> dictionary = new System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point>()

		dictionary..ctor()
		this.pointDict = dictionary

		base..ctor()
		this.reductionLength = length
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Int32 get_PointCount()
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> pointList = this.pointList
		System.Int32 _size = pointList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Void Create(MagicaReductionMesh.MeshData meshData)
		ulong local3 = 0
		ulong local4 = 0
		this.meshData = meshData
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = meshData.shareVertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    MagicaReductionMesh.PolygonLinkReduction/Point point = new MagicaReductionMesh.PolygonLinkReduction/Point()

		    point..ctor()
		    point.shareVertex = local3
		    System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> pointList = this.pointList

		    pointList.Add(point) //(T item)
		    System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> pointDict = this.pointDict
		    throw new System.NullReferenceException()
		endif
        

		.Dispose()

		if (local14 != 0)
            goto INSN_181A7DF18
        endif

		.SearchNearPointAll()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181A7DF18:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Void Reduction()
		ulong local2 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point>()

		list..ctor()

		MagicaReductionMesh.PolygonLinkReduction/Point nearPointPair = this.GetNearPointPair()

		if (nearPointPair != 0)
		    MagicaReductionMesh.PolygonLinkReduction/Point nearPoint = nearPointPair.nearPoint
		    System.Boolean local9 = nearPoint != 0

		    UnityEngine.Debug.Assert(local9) //(Boolean condition)
		    MagicaReductionMesh.MeshData/ShareVertex shareVertex = nearPointPair.shareVertex
		    MagicaReductionMesh.MeshData/ShareVertex shareVertex2 = nearPoint.shareVertex

		    list.Clear()
		    System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet = shareVertex.linkShareVertexSet

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> pointDict = this.pointDict

		        MagicaReductionMesh.PolygonLinkReduction/Point item = pointDict.Item

		        list.Add(item) //(T item)
		    endif
            
		    local4 += 1

		    .Dispose()

		    if (constant41 != 0)
                goto INSN_181A7E6FD
            endif

		    if (local4 == 0)
                goto INSN_181A7E3E1
            endif
		    System.Int32 -1 = 4294967295

		    INSN_181A7E3E1:
		    System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet2 = shareVertex2.linkShareVertexSet

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_181A7E472
            endif

		    MagicaReductionMesh.PolygonLinkReduction/Point item2 = .Item

		    list.Add(item2) //(T item)

		    INSN_181A7E472:
		    local20 += 1

		    .Dispose()

		    if (constant61 != 0)
                goto INSN_181A7E713
            endif

		    if (local20 == 0)
                goto INSN_181A7E4DF
            endif
		    System.Int32 local27 = local20 - 1

		    INSN_181A7E4DF:

		    list.Add(nearPointPair) //(T item)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_181A7E56E
            endif
		    System.Int32 24 = 24
		    local2. = 1203982336

		    INSN_181A7E56E:
		    local27 += 1

		    .Dispose()

		    if (constant78 != 0)
                goto INSN_181A7E724
            endif

		    if (local27 == 0)
                goto INSN_181A7E5EB
            endif
		    System.Int32 local33 = local27 - 1
		    local27 = local33
		    if ( == 253) local27 = local33

		    INSN_181A7E5EB:

		    .Remove(nearPoint) //(Point p)

		    .CombineVertex(shareVertex, shareVertex2) //(ShareVertex sv0, ShareVertex sv1)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_181A7E677
            endif

		    .SearchNearPoint(local2) //(Point p)

		    INSN_181A7E677:
		    local27 += 1

		    .Dispose()

		    if (constant93 != 0)
                goto INSN_181A7E72F
            endif

		    if (local27 != 0)
		        System.Int32 local41 = local27 - 1
		        local27 = local41

		        if ( == 328)
		            local27 = local41
		        endif
                
		        return
		        throw new System.NullReferenceException()

		        INSN_181A7E6FD:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181A7E713:
		        throw new System.NullReferenceException()

		        INSN_181A7E724:

		        INSN_181A7E72F:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Void AddPoint(MagicaReductionMesh.MeshData/ShareVertex sv)
		MagicaReductionMesh.PolygonLinkReduction/Point point = new MagicaReductionMesh.PolygonLinkReduction/Point()

		point..ctor()
		point.shareVertex = sv
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> pointList = this.pointList

		pointList.Add(point) //(T item)
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> pointDict = this.pointDict

		pointDict.Add(sv, point) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	MagicaReductionMesh.PolygonLinkReduction/Point GetPoint(MagicaReductionMesh.MeshData/ShareVertex sv)
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> pointDict = this.pointDict
		throw new System.NullReferenceException()

		if (local3 == 0)
		    ulong local4 = 0
		    return local4
		endif
        
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> pointDict2 = this.pointDict

		MagicaReductionMesh.PolygonLinkReduction/Point item = pointDict2.Item
		return item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Void Remove(MagicaReductionMesh.PolygonLinkReduction/Point p)
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> pointDict = this.pointDict
		MagicaReductionMesh.MeshData/ShareVertex shareVertex = p.shareVertex

		System.Boolean boolean = pointDict.Remove(shareVertex) //(TKey key)
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> pointList = this.pointList

		System.Boolean boolean2 = pointList.Remove(p) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Void SearchNearPointAll()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> pointList = this.pointList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    this.SearchNearPoint(local2) //(Point p)
		endif
        

		.Dispose()

		if (local9 != 0)
            goto INSN_181A7E8EA
        endif
		return

		INSN_181A7E8EA:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	System.Void SearchNearPoint(MagicaReductionMesh.PolygonLinkReduction/Point p)
		ulong local3 = 0
		ulong local4 = 0
		p.nearPoint = local4
		p.nearDist = 100000
		MagicaReductionMesh.MeshData/ShareVertex shareVertex = p.shareVertex
		System.Single single = shareVertex.wpos.z
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet = shareVertex.linkShareVertexSet

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local3.

		    System.Single single2 = UnityEngine.Vector3.Distance()
		    System.Single nearDist = p.nearDist

		    if (nearDist > single2)
		        System.Single reductionLength = this.reductionLength
		        p.nearDist = single2
		        System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> pointDict = this.pointDict

		        MagicaReductionMesh.PolygonLinkReduction/Point item = pointDict.Item
		        p.nearPoint = item
		    endif
            

		    .Dispose()

		    if (local18 != 0)
                goto INSN_181A7EAE5
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181A7EAE5:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.PolygonLinkReduction
	MagicaReductionMesh.PolygonLinkReduction/Point GetNearPointPair()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> pointList = this.pointList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != 0)
		          = local1.
		    endif
            

		    .Dispose()

		    if (local7 != 0)
                goto INSN_181A7E08C
            endif
		    return local2
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181A7E08C:


