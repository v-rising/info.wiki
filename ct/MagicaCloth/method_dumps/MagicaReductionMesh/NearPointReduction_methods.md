Type: NearPointReduction


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void .ctor(System.Single radius)
		System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>()

		list..ctor()
		this.pointList = list
		System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>>()

		dictionary..ctor()
		this.gridMap = dictionary
		this.gridSize = 0.05
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> dictionary2 = new System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>>()

		dictionary2..ctor()
		this.nearPointDict = dictionary2

		base..ctor()
		this.searchRadius = radius
		this.gridSize = radius
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Int32 get_PointCount()
		System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> pointList = this.pointList
		System.Int32 _size = pointList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void Create(MagicaReductionMesh.MeshData meshData)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		this.meshData = meshData
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = meshData.shareVertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.
		    MagicaReductionMesh.NearPointReduction/Point point = new MagicaReductionMesh.NearPointReduction/Point()

		    point..ctor()
		    point.shareVertex = local2
		    point.pos.z = 
		    System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> pointList = this.pointList

		    pointList.Add(point) //(T item)

		    this.AddGrid(point) //(Point p)
		endif
        

		.Dispose()

		if (local12 != 0)
            goto INSN_1836C2C9D
        endif

		.SearchNearPointAll()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1836C2C9D:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void Reduction()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>()

		list..ctor()

		MagicaReductionMesh.NearPointReduction/Point nearPointPair = this.GetNearPointPair()

		if (nearPointPair != 0)
		    MagicaReductionMesh.NearPointReduction/Point nearPoint = nearPointPair.nearPoint
		    System.Boolean local7 = nearPoint != 0

		    UnityEngine.Debug.Assert(local7) //(Boolean condition)
		    MagicaReductionMesh.MeshData/ShareVertex shareVertex = nearPointPair.shareVertex
		    MagicaReductionMesh.MeshData/ShareVertex shareVertex2 = nearPoint.shareVertex

		    list.Clear()
		    System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict = this.nearPointDict
		    throw new System.NullReferenceException()

		    if (local12 != 0)
		        System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict2 = this.nearPointDict

		        System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> item = nearPointDict2.Item

		        list.AddRange(item) //(IEnumerable`1 collection)
		        System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict3 = this.nearPointDict

		        System.Boolean boolean = nearPointDict3.Remove(nearPointPair) //(TKey key)
		    endif
            
		    System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict4 = this.nearPointDict
		    throw new System.NullReferenceException()

		    if (local18 == 0)
                goto INSN_1836C3186
            endif
		    System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict5 = this.nearPointDict

		    System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> item2 = nearPointDict5.Item

		    list.AddRange(item2) //(IEnumerable`1 collection)
		    System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict6 = this.nearPointDict

		    System.Boolean boolean2 = nearPointDict6.Remove(nearPoint) //(TKey key)

		    INSN_1836C3186:

		    list.Add(nearPointPair) //(T item)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_1836C31FC
            endif
		    System.Int32 48 = 48
		    local1. = 1203982336

		    INSN_1836C31FC:
		    local2 += 1
		    ulong local28 = 0

		    .Dispose()

		    if (local2 != 0)
                goto INSN_1836C342B
            endif

		    if (local2 == 0)
                goto INSN_1836C3289
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1836C3289:

		    .Remove(nearPoint) //(Point p)

		    .CombineVertex(shareVertex, shareVertex2) //(ShareVertex sv0, ShareVertex sv1)
		    System.Single single = shareVertex.wpos.z

		    .RemoveGrid(nearPointPair) //(Point p)
		    nearPointPair.pos.z = single

		    .AddGrid(nearPointPair) //(Point p)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1836C3362
            endif

		    .SearchNearPoint()

		    INSN_1836C3362:
		    local29 += 1

		    .Dispose()

		    if (local2 != 0)
                goto INSN_1836C3436
            endif

		    if (local29 != 0)
		        System.Int32 local41 = local29 - 1

		        if ( == 301)
		        endif
                
		        return
		        throw new System.NullReferenceException()

		        INSN_1836C342B:

		        INSN_1836C3436:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	MagicaReductionMesh.NearPointReduction/Point AddPoint(MagicaReductionMesh.MeshData/ShareVertex sv, UnityEngine.Vector3 pos)
		MagicaReductionMesh.NearPointReduction/Point point = new MagicaReductionMesh.NearPointReduction/Point()

		point..ctor()
		point.shareVertex = sv
		System.Single single = pos.z
		point.pos.z = single
		System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> pointList = this.pointList

		pointList.Add(point) //(T item)

		this.AddGrid(point) //(Point p)
		return point
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void AddGrid(MagicaReductionMesh.NearPointReduction/Point p)
		System.Single single = p.pos.z
		p.grid.m_Z = 
		System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> gridMap = this.gridMap

		System.Boolean boolean = gridMap.ContainsKey()

		if (boolean == False)
		    System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>()

		    list..ctor()

		    list.Add(p) //(T item)
		    System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> gridMap2 = this.gridMap

		    gridMap2.Add()
		    return
		endif
        
		System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> gridMap3 = this.gridMap

		System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> item = gridMap3.Item

		item.Add(p) //(T item)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void RemoveGrid(MagicaReductionMesh.NearPointReduction/Point p)
		System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> gridMap = this.gridMap
		System.Int32 int32 = p.grid.m_Z

		System.Boolean boolean = gridMap.ContainsKey()

		if (boolean == False)

		    UnityEngine.Debug.LogError("remove faild!") //(Object message)
		else
		    System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> gridMap2 = this.gridMap

		    System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> item = gridMap2.Item

		    System.Boolean boolean2 = item.Remove(p) //(T item)

		    if ( == 0)
		        System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> gridMap3 = this.gridMap

		        System.Boolean boolean3 = gridMap3.Remove()
		    endif
            

		    UnityEngine.Vector3Int zero = UnityEngine.Vector3Int.zero
		    System.Int32 int322 = zero.m_Z
		    p.grid.m_Z = int322
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void Move(MagicaReductionMesh.NearPointReduction/Point p, UnityEngine.Vector3 newpos)

		this.RemoveGrid(p) //(Point p)
		System.Single single = newpos.z
		p.pos.z = single

		this.AddGrid(p) //(Point p)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void Remove(MagicaReductionMesh.NearPointReduction/Point p)

		this.RemoveGrid(p) //(Point p)
		System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> pointList = this.pointList

		System.Boolean boolean = pointList.Remove(p) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	UnityEngine.Vector3Int GetGridPos(UnityEngine.Vector3 pos)
		  = pos.
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void SearchNearPointAll()

		if (constant1 == 0)
		endif
        
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict = this.nearPointDict

		nearPointDict.Clear()
		System.Collections.Generic.Dictionary`2<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> gridMap = this.gridMap

		System.Collections.Generic.Dictionary`2/ValueCollection<UnityEngine.Vector3Int,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> values = gridMap.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1836C38B8
        endif

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1836C3851
        endif
		ulong local13 = 0
		System.Single searchRadius = this.searchRadius

		this.SearchNearPoint(local2, searchRadius, local13) //(Point p, Single radius, Point ignorePoint)

		INSN_1836C3851:
		local3 += 1

		.Dispose()

		if (constant32 != 0)
            goto INSN_1836C38F7
        endif

		if (local3 == 0)
            goto INSN_1836C37D0
        endif
		System.Int32 -1 = 4294967295

		if ( != 92)
            goto INSN_1836C37D0
        endif

		INSN_1836C38B8:

		.Dispose()

		if (constant39 != 0)
            goto INSN_1836C3907
        endif
		return

		INSN_1836C38F7:
		throw new System.NullReferenceException()

		INSN_1836C3907:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	System.Void SearchNearPoint(MagicaReductionMesh.NearPointReduction/Point p, System.Single radius, MagicaReductionMesh.NearPointReduction/Point ignorePoint)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		MagicaReductionMesh.NearPointReduction/Point nearPoint = p.nearPoint

		if (nearPoint != 0)
		    System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict = this.nearPointDict
		    throw new System.NullReferenceException()

		    if (local9 != 0)
		        System.Collections.Generic.Dictionary`2<MagicaReductionMesh.NearPointReduction/Point,System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>> nearPointDict2 = this.nearPointDict
		        MagicaReductionMesh.NearPointReduction/Point nearPoint2 = p.nearPoint

		        System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> item = nearPointDict2.Item

		        System.Boolean boolean = item.Remove(p) //(T item)
		    endif
            
		     += 1
		    System.Int32 int32 = p.grid.m_Z

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    local4 -= local4
		    local4 -= local4
		    local4 -= local4

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 0 = 0
		    System.Int32 0 = 0
		    System.Int32 0 = 0

		    UnityEngine.Vector3Int zero = UnityEngine.Vector3Int.zero
		    System.Int32 int322 = zero.m_Z

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .ContainsKey(local27) //(TKey key)

		    if (boolean2 == False)
                goto INSN_1836C3F44
            endif

		    System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> item2 = .Item

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_1836C3EAB
            endif

		    if (local4 == constant67)
                goto INSN_1836C3DF0
            endif

		    if (local4 == constant43)
                goto INSN_1836C3DF0
            endif
		      = local4.

		    System.Single single = UnityEngine.Vector3.Distance()

		    INSN_1836C3EAB:
		    local5 += 1

		    .Dispose()

		    if (local5 != 0)
                goto INSN_1836C409E
            endif

		    if (local5 == 0)
                goto INSN_1836C3F44
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1836C3F44:
		    int322 += 1
		    int322 += 1

		    if ( != 0)
                goto INSN_1836C3FB8
            endif
		    . = 1203982336
		    return

		    INSN_1836C3FB8:
		    throw new System.NullReferenceException()

		    if (local55 != 0)
                goto INSN_1836C4046
            endif
		    System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point>()

		    list..ctor()
		    throw new System.NullReferenceException()

		    INSN_1836C4046:

		    System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> item3 = local5.Item

		    item3.Add()
		    throw new System.NullReferenceException()

		    INSN_1836C409E:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.NearPointReduction
	MagicaReductionMesh.NearPointReduction/Point GetNearPointPair()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.NearPointReduction/Point> pointList = this.pointList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != 0)
		          = local1.
		    endif
            

		    .Dispose()

		    if (local7 != 0)
                goto INSN_1836C2E8C
            endif
		    return local2
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1836C2E8C:


