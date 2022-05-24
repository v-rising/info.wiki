Type: MeshParticleWorker


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	System.Void Create()
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> exNativeMultiHashMap = new MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32>()

		exNativeMultiHashMap..ctor()
		this.vertexToParticleMap = exNativeMultiHashMap
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> fixedNativeListWithCount = new MagicaCloth.FixedNativeListWithCount`1<System.Int32>()

		fixedNativeListWithCount..ctor()
		this.vertexToParticleList = fixedNativeListWithCount
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> vertexToParticleList = this.vertexToParticleList
		vertexToParticleList. = 4294967295
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	System.Void Release()
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> vertexToParticleMap = this.vertexToParticleMap

		vertexToParticleMap.Dispose()
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> vertexToParticleList = this.vertexToParticleList

		vertexToParticleList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	System.Void Add(System.Int32 group, System.Int32 vindex, System.Int32 pindex)
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> vertexToParticleMap = this.vertexToParticleMap
		vindex = pindex
		group = vindex

		vertexToParticleMap.Add(group, vindex) //(TKey key, TValue value)
		MagicaCloth.FixedNativeListWithCount`1<System.Int32> vertexToParticleList = this.vertexToParticleList
		group = vindex

		System.Int32 int32 = vertexToParticleList.Add(group) //(T element)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>> groupCreateDict = this.groupCreateDict
		throw new System.NullReferenceException()

		if (local8 == 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>> groupCreateDict2 = this.groupCreateDict
		    System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData> list = new System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>()

		    list..ctor()
		    throw new System.NullReferenceException()
		endif
        
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>> groupCreateDict3 = this.groupCreateDict

		System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData> item = groupCreateDict3.Item

		item.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	System.Void RemoveGroup(System.Int32 group)
		. = 18446744073709551614
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>> groupCreateDict = this.groupCreateDict
		throw new System.NullReferenceException()

		if (local5 != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>> groupCreateDict2 = this.groupCreateDict

		    System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData> item = groupCreateDict2.Item

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> vertexToParticleMap = this.vertexToParticleMap

		        vertexToParticleMap.Remove(local2, local2) //(TKey key, TValue value)
		        MagicaCloth.FixedNativeListWithCount`1<System.Int32> vertexToParticleList = this.vertexToParticleList

		        vertexToParticleList.Remove(local2) //(T element)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_182208663
            endif

		    System.Boolean boolean2 = .Remove()
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182208663:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	System.Void Warmup()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	Unity.Jobs.JobHandle PreUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.

		System.Int32 local2 = .Count

		if (local2 != 0)
		      = jobHandle.
		    ulong local3 = 0
		     += 16
		      = local3.
		      = local3.
		      = jobHandle.

		    Unity.Collections.NativeArray`1<T> local4 = .ToJobArray()
		      = jobHandle.



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	Unity.Jobs.JobHandle PostUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.

		System.Int32 local2 = .Count

		if (local2 != 0)
		      = jobHandle.
		    ulong local3 = 0

		    Unity.Collections.NativeArray`1<T> local4 = .ToJobArray()
		      = jobHandle.



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>>()

		dictionary..ctor()
		this.groupCreateDict = dictionary

		base..ctor()
		return


