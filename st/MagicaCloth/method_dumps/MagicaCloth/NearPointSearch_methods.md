Type: NearPointSearch


	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void Create(Unity.Mathematics.float3[] positionList, System.Single radius)

		base.Create(radius) //(Single gridSize)
		ulong local4 = 0
		this.radius = radius
		System.Int32 length = positionList.Length

		if (local4 < length)
		    System.Int32 0 = 0

		    this.AddPoint()
		    local4 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void SearchNearPointAll()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap = this.gridMap

		System.Collections.Generic.Dictionary`2/ValueCollection<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> values = gridMap.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		          = local1.
		          = local1.

		        this.SearchNearPoint()
		    endif
            
		    local2 += 1

		    .Dispose()

		    if (constant31 != 0)
                goto INSN_181BF6675
            endif

		    if (local2 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 85)
		        endif
                

		        .Dispose()

		        if (constant38 != 0)
                    goto INSN_181BF6685
                endif
		        return
		        throw new System.NullReferenceException()

		        INSN_181BF6675:
		        throw new System.NullReferenceException()

		        INSN_181BF6685:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void SearchNearPoint(System.Int32 id, Unity.Mathematics.float3 pos)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Single single = pos.z

		Unity.Mathematics.int3 gridPos = MagicaCloth.GridHash.GetGridPos()
		System.Int32 int32 = gridPos.z
		System.Single single2 = pos.z
		local10 = single

		Unity.Mathematics.int3 gridPos2 = MagicaCloth.GridHash.GetGridPos()
		System.Int32 int322 = gridPos2.z

		System.UInt32 gridHash = MagicaCloth.GridHash.GetGridHash()
		throw new System.NullReferenceException()

		if (local25 != 0)

		    System.Collections.Generic.List`1<MagicaCloth.GridHash/Point> item = .Item

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if ( != id)
		              = local3.
		            System.Single single3 = pos.z

		            System.Single single4 = Unity.Mathematics.math.length()
		              = local3.
		        endif
                
		        local4 += 1

		        .Dispose()

		        if (constant41 != 0)
                    goto INSN_181BF6F7C
                endif

		        if (local4 == 0)
                    goto INSN_181BF6E9A
                endif
		        System.Int32 -1 = 4294967295
		    endif
            
		    int32 += 1
		     += 1
		    local19 += 1

		    if ( >= 0)
                goto INSN_181BF6F3A
            endif
		    int322 = id
		    throw new System.NullReferenceException()

		    if (local36 == 0)
                goto INSN_181BF6F1F
            endif
		    int322 = id

		    System.Boolean boolean2 = local19.Remove(int322) //(TKey key)
		    int322 = id

		    System.Boolean boolean3 = local19.Remove(int322) //(TKey key)

		    INSN_181BF6F1F:
		    return

		    INSN_181BF6F3A:
		    int322 = id
		    throw new System.NullReferenceException()
		    int322 = id
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181BF6F7C:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void SearchNearPoint(Unity.Mathematics.float3 pos, System.Single r)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Single single = pos.z
		single = r

		Unity.Mathematics.int3 gridPos = MagicaCloth.GridHash.GetGridPos()
		System.Int32 int32 = gridPos.z
		System.Single single2 = pos.z
		local7 = single

		Unity.Mathematics.int3 gridPos2 = MagicaCloth.GridHash.GetGridPos()
		System.Int32 int322 = gridPos2.z

		System.UInt32 gridHash = MagicaCloth.GridHash.GetGridHash()
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap = this.gridMap
		throw new System.NullReferenceException()

		if (local22 != 0)
		    System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap2 = this.gridMap

		    System.Collections.Generic.List`1<MagicaCloth.GridHash/Point> item = gridMap2.Item

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local3.
		          = local3.

		        this.SearchNearPoint()
		    endif
            
		    local4 += 1

		    .Dispose()

		    if (constant32 != 0)
                goto INSN_181BF6A2C
            endif

		    if (local4 == 0)
                goto INSN_181BF69ED
            endif
		    System.Int32 -1 = 4294967295
		endif
        
		int32 += 1
		 += 1
		 += 1
		return
		throw new System.NullReferenceException()

		INSN_181BF6A2C:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void AddPoint(Unity.Mathematics.float3 pos, System.Int32 id)
		System.Single single = pos.z

		base.AddPoint()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void Remove(Unity.Mathematics.float3 pos, System.Int32 id)
		System.Single single = pos.z

		base.Remove()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> nearDict = this.nearDict
		throw new System.NullReferenceException()

		if (local6 != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> nearDict2 = this.nearDict

		    System.Boolean boolean = nearDict2.Remove(id) //(TKey key)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Single> distDict = this.distDict

		    System.Boolean boolean2 = distDict.Remove(id) //(TKey key)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void AddLockPair(System.Int32 id1, System.Int32 id2)
		id1 = id2

		[instruction error - managed method being called is null]
		System.Collections.Generic.HashSet`1<System.UInt32> lockPairSet = this.lockPairSet

		System.Boolean boolean = lockPairSet.Add(id1) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Boolean GetNearPointPair(System.Int32& id1, System.Int32& id2)
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> nearDict = this.nearDict

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (current != 0xFFFFFFFFFFFFFFFF)
		        TKey local13 = current.key
		        TKey local14 = current.key

		        [instruction error - managed method being called is null]
		        System.Collections.Generic.HashSet`1<System.UInt32> lockPairSet = this.lockPairSet

		        System.Boolean boolean2 = lockPairSet.Contains(boolean) //(T item)

		        if (boolean2 == False)
		            System.Collections.Generic.Dictionary`2<System.Int32,System.Single> distDict = this.distDict
		            TKey local18 = current.key

		            System.Single item = distDict.Item

		            if (item <= this.radius)
		                TKey local20 = current.key
		                TKey local21 = current.key
		            endif
                    

		            .Dispose()

		            if (local23 != 0)
                        goto INSN_181BF633C
                    endif
		            return True
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_181BF633C:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.String ToString()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> nearDict = this.nearDict

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Single> distDict = this.distDict
		    TKey local12 = current.key

		    System.Single item = distDict.Item

		    System.String string = System.String.Format("[{0}] -> {1} {2}
            ", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		    System.String string2 = System.String.Concat("", string) //(String str0, String str1)
		endif
        

		.Dispose()

		if (local17 != 0)
            goto INSN_181BF71FA
        endif
		return local4
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181BF71FA:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NearPointSearch
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary..ctor()
		this.nearDict = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,System.Single> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Single>()

		dictionary2..ctor()
		this.distDict = dictionary2
		System.Collections.Generic.HashSet`1<System.UInt32> hashSet = new System.Collections.Generic.HashSet`1<System.UInt32>()

		hashSet..ctor()
		this.lockPairSet = hashSet

		base..ctor()
		return


