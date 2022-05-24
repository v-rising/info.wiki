Type: ShareVertex


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void AddLink(MagicaReductionMesh.MeshData/ShareVertex mv)
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet = this.linkShareVertexSet

		System.Boolean boolean = linkShareVertexSet.Add(mv) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void ReplaseLink(MagicaReductionMesh.MeshData/ShareVertex old, MagicaReductionMesh.MeshData/ShareVertex mv)
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet = this.linkShareVertexSet

		System.Boolean boolean = linkShareVertexSet.Contains(old) //(T item)

		if (boolean != False)
		    System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet2 = this.linkShareVertexSet

		    System.Boolean boolean2 = linkShareVertexSet2.Remove(old) //(T item)
		    System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> linkShareVertexSet3 = this.linkShareVertexSet

		    System.Boolean boolean3 = linkShareVertexSet3.Add(mv) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void RecalcCoordinate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.wpos.z = single

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single2 = zero2.z
		this.wnor = single2

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		System.Single single3 = zero3.z
		this.wtan.z = single3
		ulong local13 = 0

		UnityEngine.Vector2 zero4 = UnityEngine.Vector2.zero
		this.uv = zero4
		this.uv.y = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList = this.vertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local1.
		    System.Single single4 = this.wpos.z
		    this.wpos.z = local1
		    local2 += 1
		endif
        

		.Dispose()

		if (local20 != 0)
            goto INSN_18208659C
        endif

		if ( > 0)
            goto INSN_182086497
        endif
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182086497:
		  = local2.
		  = local2.
		  = local21.

		if ( > 0)
            goto INSN_1820864D5
        endif
		ulong local22 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1820864D5:
		  = local2.
		  = local2.
		  = local22.

		if ( > 0)
            goto INSN_182086513
        endif
		ulong local23 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182086513:
		  = local2.
		  = local2.
		  = local23.
		  = local23.

		System.Single magnitude = local8.magnitude

		UnityEngine.Debug.Assert()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18208659C:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void CalcNormalTangentFromTriangle()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/Triangle> linkTriangleSet = this.linkTriangleSet

		if ( > local3)

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = zero.z
		    this.wnor = single

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single2 = zero2.z
		    this.wtan = single2
		    System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/Triangle> linkTriangleSet2 = this.linkTriangleSet

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local2.
		          = local2.
		        this.wnor = boolean
		          = local2.
		          = local2.
		        this.wtan = boolean
		    endif
            

		    .Dispose()

		    if (local17 != 0)
                goto INSN_182085EC4
            endif

		    local7.Normalize()

		    local11.Normalize()

		    System.Single sqrMagnitude = local7.sqrMagnitude

		    if (local17 != 0)
                goto INSN_182085EA9
            endif

		    UnityEngine.Debug.LogAssertion("Calc triangle normal = 0!") //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182085EC4:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	UnityEngine.Vector3 CalcLocalPos(UnityEngine.Vector3 pos)
		  = pos.
		  = pos.

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()
		  = pos.

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	UnityEngine.Vector3 CalcLocalDir(UnityEngine.Vector3 dir)
		  = dir.
		  = dir.

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	UnityEngine.Matrix4x4 CalcWorldToLocalMatrix()

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Vector3 one = UnityEngine.Vector3.one

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Matrix4x4 inverse = this.inverse
		il2cppMethodInfo. = constant4
		System.Single single = inverse.m01
		il2cppMethodInfo. = single
		System.Single single2 = inverse.m02
		il2cppMethodInfo. = single2
		System.Single single3 = inverse.m03
		il2cppMethodInfo. = single3
		System.Single single4 = inverse.m01
		this. = constant5
		System.Single single5 = inverse.m02
		this.sindex = single4
		System.Single single6 = inverse.m03
		this.wnor = single5
		this.wtan.y = single6
		return this



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void CalcBoneWeight(MagicaReductionMesh.ReductionMesh/ReductionWeightMode weightMode, System.Single weightPow)

		if (weightMode != 0)

		    if (weightMode != 0)

		        if (weightMode == 1)

		            this.CalcBoneWeight_DistanceAverage(weightPow) //(Single weightPow)
		            return
		        endif
                

		        this.CalcBoneWeight_Average()
		        return
		    endif
            

		    this.CalcBoneWeight_Distance(weightPow) //(Single weightPow)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void CalcBoneWeight_DistanceAverage(System.Single weightPow)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList = this.vertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.
		    System.Single single = this.wpos.z

		    System.Single single2 = UnityEngine.Vector3.Distance()
		    weightPow = single2

		    System.Single single3 = UnityEngine.Mathf.Max(local4, weightPow) //(Single a, Single b)
		endif
        
		local3 += 1

		.Dispose()

		if (constant40 != 0)
            goto INSN_1820851F6
        endif

		if (local3 == 0)
            goto INSN_182084BEE
        endif
		System.Int32 -1 = 4294967295

		INSN_182084BEE:
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData>()

		list..ctor()

		if ( != 0)
            goto INSN_182084F5A
        endif

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_182084EEB
        endif
		  = local2.

		System.Single single4 = UnityEngine.Vector3.Distance()
		ulong local23 = 0

		System.Single single5 = UnityEngine.Mathf.Clamp01(1) //(Single value)
		  = local2.

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_182084E57
        endif
		MagicaReductionMesh.MeshData/ShareVertex/<>c__DisplayClass20_0 enumeratorInstance = new MagicaReductionMesh.MeshData/ShareVertex/<>c__DisplayClass20_0()

		enumeratorInstance..ctor()
		enumeratorInstance.w = local2
		System.Predicate`1<MagicaReductionMesh.MeshData/WeightData> predicate = new System.Predicate`1<MagicaReductionMesh.MeshData/WeightData>()

		predicate..ctor(enumeratorInstance, {'<CalcBoneWeight_DistanceAverage>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		MagicaReductionMesh.MeshData/WeightData weightData = list.Find(predicate) //(Predicate`1 match)

		if (weightData != 0)
            goto INSN_182084E33
        endif
		MagicaReductionMesh.MeshData/WeightData weightData2 = new MagicaReductionMesh.MeshData/WeightData()

		weightData2.Dispose()
		System.Int32 boneIndex = weightData2.boneIndex
		weightData2.boneIndex = boneIndex

		list.Add(weightData2) //(T item)

		INSN_182084E33:
		System.Single boneWeight = weightData2.boneWeight
		weightData2.boneWeight = boneWeight

		INSN_182084E57:
		local16 += 1

		.Dispose()

		if (constant86 != 0)
            goto INSN_182085221
        endif

		if (local16 == 0)
            goto INSN_182084C60
        endif
		System.Int32 local38 = local16 - 1

		if ( != 357)
            goto INSN_182084C60
        endif

		INSN_182084EEB:
		local38 += 1

		.Dispose()

		if (constant94 != 0)
            goto INSN_182085236
        endif

		if (local38 == 0)
            goto INSN_182084F4E
        endif
		System.Int32 local41 = local38 - 1

		if ( == 477)
            goto INSN_18208503F
        endif

		INSN_182084F4E:

		INSN_182084F5A:
		  = local3.

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_182085008
        endif
		MagicaReductionMesh.MeshData/WeightData weightData3 = new MagicaReductionMesh.MeshData/WeightData()

		weightData3.Dispose()
		  = local2.
		weightData3.boneIndex = weightData3
		  = local2.
		weightData3.boneWeight = constant104

		list.Add(weightData3) //(T item)

		INSN_182085008:
		ulong local48 = 0

		.Dispose()

		if (constant113 != 0)
            goto INSN_18208525D
        endif

		INSN_18208503F:

		if ( <= 1)
            goto INSN_182085197
        endif
		System.Comparison`1<MagicaReductionMesh.MeshData/WeightData> <>9__20_0 = MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9__20_0

		if (<>9__20_0 != 0)
            goto INSN_1820850F3
        endif
		MagicaReductionMesh.MeshData/ShareVertex/<>c <>c = MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9
		System.Comparison`1<MagicaReductionMesh.MeshData/WeightData> comparison = new System.Comparison`1<MagicaReductionMesh.MeshData/WeightData>()

		comparison..ctor(<>c, {'<CalcBoneWeight_DistanceAverage>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9 = comparison

		INSN_1820850F3:

		list.Sort(comparison) //(Comparison`1 comparison)
		System.Int32 _size = list._size

		if (_size <= 4)
            goto INSN_182085127
        endif
		_size += 18446744073709551612
		System.Int64 local53 = 4

		list.RemoveRange(local53, _size) //(Int32 index, Int32 count)

		INSN_182085127:

		.AdjustWeight(list) //(List`1 sumlist)
		System.Int64 local55 = 32
		System.Int32 _size2 = list._size

		if (local48 >= _size2)
            goto INSN_18208519F
        endif
		ulong local57 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		 local59 = _items[local55]
		local48 += 1
		local55 += 8

		list.RemoveAt(local48) //(Int32 index)

		INSN_182085197:

		INSN_18208519F:

		.AdjustWeight(list) //(List`1 sumlist)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820851F6:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182085221:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182085236:

		INSN_18208525D:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void CalcBoneWeight_Average()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData>()

		list..ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList = this.vertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		        MagicaReductionMesh.MeshData/ShareVertex/<>c__DisplayClass21_0 enumeratorInstance = new MagicaReductionMesh.MeshData/ShareVertex/<>c__DisplayClass21_0()

		        enumeratorInstance..ctor()
		        enumeratorInstance.w = local2
		        System.Predicate`1<MagicaReductionMesh.MeshData/WeightData> predicate = new System.Predicate`1<MagicaReductionMesh.MeshData/WeightData>()

		        predicate..ctor(enumeratorInstance, {'<CalcBoneWeight_Average>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        MagicaReductionMesh.MeshData/WeightData weightData = list.Find(predicate) //(Predicate`1 match)

		        if (weightData == 0)
		            MagicaReductionMesh.MeshData/WeightData weightData2 = new MagicaReductionMesh.MeshData/WeightData()

		            weightData2.Dispose()
		            System.Int32 boneIndex = weightData2.boneIndex
		            weightData2.boneIndex = boneIndex

		            list.Add(weightData2) //(T item)
		        endif
                
		        System.Single boneWeight = weightData.boneWeight
		        weightData.boneWeight = boneWeight
		    endif
            
		    local3 += 1

		    .Dispose()

		    if (constant60 != 0)
                goto INSN_182084897
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 170)
		        endif
                
		        ulong local24 = 0

		        .Dispose()

		        if (constant67 != 0)
                    goto INSN_1820848AC
                endif
		        System.Comparison`1<MagicaReductionMesh.MeshData/WeightData> <>9__21_0 = MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9__21_0

		        if (<>9__21_0 != 0)
                    goto INSN_182084791
                endif
		        MagicaReductionMesh.MeshData/ShareVertex/<>c <>c = MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9
		        System.Comparison`1<MagicaReductionMesh.MeshData/WeightData> comparison = new System.Comparison`1<MagicaReductionMesh.MeshData/WeightData>()

		        comparison..ctor(<>c, {'<CalcBoneWeight_Average>b__21_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9 = comparison

		        INSN_182084791:

		        list.Sort(comparison) //(Comparison`1 comparison)
		        System.Int32 _size = list._size

		        if (_size <= 4)
                    goto INSN_1820847CE
                endif
		        _size += 18446744073709551612
		        System.Int64 local29 = 4

		        list.RemoveRange(local29, _size) //(Int32 index, Int32 count)

		        INSN_1820847CE:

		        .AdjustWeight(list) //(List`1 sumlist)
		        System.Int64 local31 = 32
		        System.Int32 _size2 = list._size

		        if (local24 >= _size2)
                    goto INSN_18208483B
                endif
		        ulong local33 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = list._items
		         local35 = _items[local31]
		        local24 += 1
		        local31 += 8

		        list.RemoveAt(local24) //(Int32 index)

		        INSN_18208483B:

		        .AdjustWeight(list) //(List`1 sumlist)
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182084897:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1820848AC:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void AdjustWeight(System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> sumlist)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		endif
        
		local3 += 1

		.Dispose()

		if (constant16 != 0)
            goto INSN_1820842AC
        endif

		if (local3 == 0)
            goto INSN_1820841F0
        endif
		System.Int32 -1 = 4294967295

		INSN_1820841F0:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_18208425F
        endif
		  = local2.
		local2. = constant27

		INSN_18208425F:

		.Dispose()

		if (constant32 != 0)
            goto INSN_1820842BD
        endif
		return
		throw new System.NullReferenceException()

		INSN_1820842AC:
		throw new System.NullReferenceException()

		INSN_1820842BD:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void CalcBoneWeight_Distance(System.Single weightPow)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> vertexList = this.vertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.
		    System.Single single = this.wpos.z

		    System.Single single2 = UnityEngine.Vector3.Distance()
		    weightPow = single2

		    System.Single single3 = UnityEngine.Mathf.Max(local4, weightPow) //(Single a, Single b)
		endif
        
		local3 += 1

		.Dispose()

		if (constant38 != 0)
            goto INSN_1820859A4
        endif

		if (local3 == 0)
            goto INSN_182085541
        endif
		System.Int32 -1 = 4294967295

		INSN_182085541:
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData>()

		list..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_18208583B
        endif
		ulong local20 = 0

		if (local4 <= local20)
            goto INSN_182085654
        endif
		  = local2.

		System.Single single4 = UnityEngine.Vector3.Distance()
		weightPow = single4
		ulong local23 = 0

		System.Single single5 = UnityEngine.Mathf.Clamp01(1) //(Single value)

		INSN_182085654:
		  = local2.

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1820857B1
        endif
		MagicaReductionMesh.MeshData/ShareVertex/<>c__DisplayClass23_0 enumeratorInstance = new MagicaReductionMesh.MeshData/ShareVertex/<>c__DisplayClass23_0()

		enumeratorInstance..ctor()
		enumeratorInstance.w = local2
		System.Predicate`1<MagicaReductionMesh.MeshData/WeightData> predicate = new System.Predicate`1<MagicaReductionMesh.MeshData/WeightData>()

		predicate..ctor(enumeratorInstance, {'<CalcBoneWeight_Distance>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		MagicaReductionMesh.MeshData/WeightData weightData = list.Find(predicate) //(Predicate`1 match)

		if (weightData != 0)
            goto INSN_182085786
        endif
		MagicaReductionMesh.MeshData/WeightData weightData2 = new MagicaReductionMesh.MeshData/WeightData()

		weightData2.Dispose()
		System.Int32 boneIndex = weightData2.boneIndex
		weightData2.boneIndex = boneIndex

		list.Add(weightData2) //(T item)

		INSN_182085786:
		System.Single boneWeight = weightData2.boneWeight

		System.Single single6 = UnityEngine.Mathf.Clamp01(boneWeight) //(Single value)
		weightData2.boneWeight = single6

		INSN_1820857B1:
		local15 += 1

		.Dispose()

		if (constant82 != 0)
            goto INSN_1820859CF
        endif

		if (local15 == 0)
            goto INSN_1820855A4
        endif
		System.Int32 local39 = local15 - 1

		if ( != 337)
            goto INSN_1820855A4
        endif

		INSN_18208583B:

		.Dispose()

		if (constant90 != 0)
            goto INSN_1820859E4
        endif
		System.Comparison`1<MagicaReductionMesh.MeshData/WeightData> <>9__23_0 = MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9__23_0

		if (<>9__23_0 != 0)
            goto INSN_182085915
        endif
		MagicaReductionMesh.MeshData/ShareVertex/<>c <>c = MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9
		System.Comparison`1<MagicaReductionMesh.MeshData/WeightData> comparison = new System.Comparison`1<MagicaReductionMesh.MeshData/WeightData>()

		comparison..ctor(<>c, {'<CalcBoneWeight_Distance>b__23_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		MagicaReductionMesh.MeshData/ShareVertex/<>c.<>9 = comparison

		INSN_182085915:

		list.Sort(comparison) //(Comparison`1 comparison)
		System.Int32 _size = list._size

		if (_size <= 4)
            goto INSN_182085952
        endif
		_size += 18446744073709551612
		System.Int64 local45 = 4

		list.RemoveRange(local45, _size) //(Int32 index, Int32 count)

		INSN_182085952:

		.AdjustWeight(list) //(List`1 sumlist)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820859A4:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820859CF:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820859E4:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	UnityEngine.BoneWeight GetBoneWeight()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 32 = 32

		while (local2 < )
		    ulong local3 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local1.

		    if (local2 == 0)
		          = local1.

		        [instruction error - managed method being called is null]
		          = local1.

		        [instruction error - managed method being called is null]
		    else

		        if (local2 == 1)
		              = local1.

		            [instruction error - managed method being called is null]
		              = local1.

		            [instruction error - managed method being called is null]
		        else

		            if (local2 == 2)
		                  = local1.

		                [instruction error - managed method being called is null]
		                  = local1.

		                [instruction error - managed method being called is null]
		            else

		                if (local2 == 3)
		                      = local1.

		                    [instruction error - managed method being called is null]
		                      = local1.

		                    [instruction error - managed method being called is null]
		                endif
                        
		                local2 += 1
		                 += 8
		            endwhile
                    
		            this. = local1
		            this.sindex = local1
		            return this
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/ShareVertex
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/WeightData>()

		list..ctor()
		this.boneWeightList = list
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex> list2 = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Vertex>()

		list2..ctor()
		this.vertexList = list2
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex> hashSet = new System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/ShareVertex>()

		hashSet..ctor()
		this.linkShareVertexSet = hashSet
		System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/Triangle> hashSet2 = new System.Collections.Generic.HashSet`1<MagicaReductionMesh.MeshData/Triangle>()

		hashSet2..ctor()
		this.linkTriangleSet = hashSet2

		base..ctor()
		return


