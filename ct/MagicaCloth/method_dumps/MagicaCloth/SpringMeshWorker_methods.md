Type: SpringMeshWorker


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	System.Void Create()
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,MagicaCloth.SpringMeshWorker/SpringData> exNativeMultiHashMap = new MagicaCloth.ExNativeMultiHashMap`2<System.Int32,MagicaCloth.SpringMeshWorker/SpringData>()

		exNativeMultiHashMap..ctor()
		this.springMap = exNativeMultiHashMap
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> fixedNativeListWithCount = new MagicaCloth.FixedNativeListWithCount`1<System.Int32>()

		fixedNativeListWithCount..ctor()
		this.springVertexList = fixedNativeListWithCount
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> springVertexList = this.springVertexList
		springVertexList. = 4294967295
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	System.Void Release()
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,MagicaCloth.SpringMeshWorker/SpringData> springMap = this.springMap

		springMap.Dispose()
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> springVertexList = this.springVertexList

		springVertexList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	System.Void Add(System.Int32 group, System.Int32 vertexIndex, System.Int32 particleIndex, System.Single weight)

		[instruction error - managed method being called is null]

		if (List`1 == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local7 = 0

		if (List`1 != 0)
            goto INSN_18361C83C
        endif

		if (local7 <= 0x3F800000)
            goto INSN_18361C83F
        endif

		INSN_18361C83C:
		ulong local8 = 0

		INSN_18361C83F:
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,MagicaCloth.SpringMeshWorker/SpringData> springMap = this.springMap

		springMap.Add()
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> springVertexList = this.springVertexList

		System.Int32 int32 = springVertexList.Add(vertexIndex) //(T element)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>> groupIndexDict = this.groupIndexDict
		vertexIndex = group
		throw new System.NullReferenceException()

		if (local13 != 0)
            goto INSN_18361C8E6
        endif
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>> groupIndexDict2 = this.groupIndexDict
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		throw new System.NullReferenceException()

		INSN_18361C8E6:
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>> groupIndexDict3 = this.groupIndexDict

		System.Collections.Generic.List`1<System.Int32> item = groupIndexDict3.Item
		group = vertexIndex

		item.Add(group) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	System.Void RemoveGroup(System.Int32 group)
		. = 18446744073709551614
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>> groupIndexDict = this.groupIndexDict
		throw new System.NullReferenceException()

		if (local5 != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>> groupIndexDict2 = this.groupIndexDict

		    System.Collections.Generic.List`1<System.Int32> item = groupIndexDict2.Item

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        MagicaCloth.FixedNativeListWithCount`1<System.Int32> springVertexList = this.springVertexList

		        springVertexList.Remove(local2) //(T element)
		        MagicaCloth.ExNativeMultiHashMap`2<System.Int32,MagicaCloth.SpringMeshWorker/SpringData> springMap = this.springMap

		        springMap.Remove(local2) //(TKey key)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_18361D069
            endif

		    System.Boolean boolean2 = .Remove()
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18361D069:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	System.Void Warmup()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	Unity.Jobs.JobHandle PreUpdate(Unity.Jobs.JobHandle jobHandle)
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	Unity.Jobs.JobHandle PostUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.

		if ( != 0)
		      = jobHandle.
		    ulong local2 = 0

		    Unity.Collections.NativeArray`1<T> local3 = .ToJobArray()
		      = jobHandle.



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SpringMeshWorker
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>>()

		dictionary..ctor()
		this.groupIndexDict = dictionary

		this.Warmup()
		return


