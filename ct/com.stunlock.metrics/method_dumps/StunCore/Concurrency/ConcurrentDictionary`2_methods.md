Type: ConcurrentDictionary`2


	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	TValue get_Item(TKey key)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    return local2
		    throw new System.NullReferenceException()
		endif
        
		System.Collections.Generic.KeyNotFoundException keyNotFoundException = new System.Collections.Generic.KeyNotFoundException()

		keyNotFoundException..ctor()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void set_Item(TKey key, TValue value)

		System.Boolean boolean = this.TryAddInternal()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Int32 get_Count()
		. = 18446744073709551614
		ulong local1 = 0

		this.AcquireAllLocks()
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		System.Int32[] m_countPerLock = m_tables.m_countPerLock

		if (local1 < m_countPerLock.Length)
		    StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables2 = this.m_tables
		    System.Int32[] m_countPerLock2 = m_tables2.m_countPerLock
		    local1 += 1
		endif
        
		  = local1.

		if (local6 != 0)
            goto INSN_182C5AAA8
        endif
		return local1
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C5AAA8:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.Generic.ICollection`1<TKey> get_Keys()

		System.String playerId = base.PlayerId
		return playerId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.Generic.ICollection`1<TValue> get_Values()

		System.String playerId = base.PlayerId
		return playerId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Object System.Collections.IDictionary.get_Item(System.Object key)

		if (key != 0)

		    if (constant2 != 0)
		        local3 = key

		        System.Boolean boolean = this.TryGetValue()

		        if (boolean != False)
		            return local2
		        endif
                
		    endif
            
		    System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		    argumentNullException..ctor("key") //(String paramName)



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void System.Collections.IDictionary.set_Item(System.Object key, System.Object value)

		if (key != 0)

		    if (constant2 == 0)
                goto INSN_182C5640D
            endif

		    if (constant8 == 0)
                goto INSN_182C5639F
            endif

		    if (value == 0)
		    else

		        if (constant15 == 0)
                    goto INSN_182C5638D
                endif
		    endif
            
		    local4 = key

		    System.String playerId = base.PlayerId
		    return
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("key") //(String paramName)

		INSN_182C5639F:
		throw new System.NullReferenceException()
		System.String _message = argumentNullException._message
		  = _message.
		  = this.
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("ConcurrentDictionary_TypeOfValueIncorrect") //(String message)



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean System.Collections.ICollection.get_IsSynchronized()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Object System.Collections.ICollection.get_SyncRoot()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor("ConcurrentCollection_SyncRoot_NotSupported") //(String message)



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	static System.Int32 get_DefaultConcurrencyLevel()
		ulong local0 = 0

		System.Int32 processorCount = System.Environment.ProcessorCount
		return processorCount



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	static System.Boolean IsValueWriteAtomic()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Boolean isClass = typeFromHandle.IsClass

		if (isClass == False)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Boolean' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean = typeFromHandle.Equals(typeFromHandle2) //(Object obj)

		    if (boolean == False)

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Char' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean2 = typeFromHandle.Equals(typeFromHandle3) //(Object obj)

		        if (boolean2 == False)

		            System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Byte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean3 = typeFromHandle.Equals(typeFromHandle4) //(Object obj)

		            if (boolean3 == False)

		                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'SByte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean4 = typeFromHandle.Equals(typeFromHandle5) //(Object obj)

		                if (boolean4 == False)

		                    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Int16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean5 = typeFromHandle.Equals(typeFromHandle6) //(Object obj)

		                    if (boolean5 == False)

		                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'UInt16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        System.Boolean boolean6 = typeFromHandle.Equals(typeFromHandle7) //(Object obj)

		                        if (boolean6 == False)

		                            System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                            System.Boolean boolean7 = typeFromHandle.Equals(typeFromHandle8) //(Object obj)

		                            if (boolean7 == False)

		                                System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'UInt32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                System.Boolean boolean8 = typeFromHandle.Equals(typeFromHandle9) //(Object obj)

		                                if (boolean8 == False)

		                                    System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                    System.Boolean boolean9 = typeFromHandle.Equals(typeFromHandle10) //(Object obj)

		                                    if (boolean9 != False)
                                                goto INSN_182C52525
                                            endif
		                                    ulong local40 = 0

		                                    [instruction error - managed method being called is null]

		                                    if (boolean9 != True)
                                                goto INSN_182C52525
                                            endif

		                                    System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'Double' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                    System.Boolean boolean10 = typeFromHandle.Equals(typeFromHandle11) //(Object obj)

		                                    if (boolean10 == False)

		                                        System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'Int64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                        System.Boolean boolean11 = typeFromHandle.Equals(typeFromHandle12) //(Object obj)
		                                        return boolean11
		                                    endif
                                            

		                                    INSN_182C52525:
		                                    return True
		                                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void .ctor()

		System.Int32 defaultConcurrencyLevel = StunCore.Concurrency.ConcurrentDictionary`2<TKey,TValue>.get_DefaultConcurrencyLevel()

		System.Collections.Generic.EqualityComparer`1<TKey> default = System.Collections.Generic.EqualityComparer`1<TKey>.get_Default()

		this..ctor(defaultConcurrencyLevel, 31, True, default) //(Int32 , Int32 , Boolean , IEqualityComparer`1 )
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void InitializeFromCollection(System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> collection)
		ulong local3 = 0

		if (constant6 == 0)
            goto INSN_182C51B80
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local3 < constant6)
		    local3 += local3

		    if ( == constant16)
                goto INSN_182C51B69
            endif
		    local3 += 1
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean = this.TryAddInternal()

		if (boolean == False)
            goto INSN_182C51C21
        endif
		endwhile
    
		goto INSN_182C51C94
    
		 += constant26
		boolean += 

		INSN_182C51B80:

		if (local5 == 0)
        goto INSN_182C51BB8
    endif
		ulong local14 = 0

		INSN_182C51BB8:

		if (local13 != 0)
        goto INSN_182C51C9A
    endif
		  = .
		return
		throw new System.NullReferenceException()

		INSN_182C51C21:
		throw new System.NullReferenceException()

		System.String resource = .GetResource("ConcurrentDictionary_SourceContainsDuplicateKeys") //(String )
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(resource) //(String message)
		throw new System.NullReferenceException()

		INSN_182C51C94:
		throw new System.NullReferenceException()

		INSN_182C51C9A:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void .ctor(System.Int32 concurrencyLevel, System.Int32 capacity, System.Boolean growLockArray, System.Collections.Generic.IEqualityComparer`1<TKey> comparer)

		base..ctor()

		if (constant9 != 0)
		    if (capacity >= concurrencyLevel) concurrencyLevel = capacity
		    System.Object[] local6 = new System.Object[concurrencyLevel]
		    ulong local7 = 0
		    System.Int32 length = local6.Length

		    if (local7 < length)
		        System.Object object = new System.Object()

		        object..ctor()

		        if (object != 0)

		            if (object == 0)
                        goto INSN_182C5A44C
                    endif
		        endif
                
		        local7 += 4
		        object. = object
		        local7 += 1
		    endif
            
		    System.Int32[] local11 = new System.Int32[length]
		      = capacity.

		    if ( != 1)
                goto INSN_182C5A389
            endif

		    INSN_182C5A389:
		    length = concurrencyLevel
		      = new [0]
		      = concurrencyLevel.
		      = length.

		    if ( != 1)
                goto INSN_182C5A3BA
            endif

		    INSN_182C5A3BA:
		      = new ()
		      = concurrencyLevel.
		      = length.
		    this.m_tables = local11
		    this.m_comparer = 0
		    this.m_growLockArray = 0
		    System.Int32 length2 = local11.Length
		    this. = length2
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("comparer") //(String paramName)



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean TryAdd(TKey key, TValue value)

		System.Boolean boolean = this.TryAddInternal()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean ContainsKey(TKey key)

		System.Boolean boolean = this.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean TryRemove(TKey key, TValue& value)
		return constant2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean TryRemoveInternal(TKey key, TValue& value, System.Boolean matchValue, TValue oldValue)
		. = 18446744073709551614
		ulong local5 = 0
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		System.Collections.Generic.IEqualityComparer`1<TKey> m_comparer = this.m_comparer
		  = this.

		if ( == 1)
		endif
        

		if (local5 >= local8)
            goto INSN_182C596CB
        endif
		local5 += local5

		if (local5 == local8)
            goto INSN_182C59770
        endif
		local5 += 1

		INSN_182C596CB:
		  = local5.
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets
		System.Object[] m_locks = m_tables.m_locks
		  = m_comparer.
		  = local5.
		System.Int32 length = m_locks.Length
		System.Int32 length2 = m_buckets.Length
		System.Object[] m_locks2 = m_tables.m_locks

		INSN_182C59770:
		local5 += local5
		 += 328
		 += constant4
		System.Object object = m_locks2[]

		System.Threading.Monitor.Enter()

		if (m_tables != )
            goto INSN_182C59A50
        endif
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets2 = m_tables.m_buckets
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets2[]

		if (node != 0)
		    TKey m_key = node.m_key
		      = object.

		    if ( == 1)
		    endif
            

		    if (local5 >= local22)
                goto INSN_182C59858
            endif
		    local5 += local5

		    if (local5 == local22)
                goto INSN_182C59897
            endif
		    local5 += 1

		    INSN_182C59858:
		      = local5.

		    if (local5 != 0)
                goto INSN_182C598AE
            endif
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> m_next = node.m_next
		endwhile
        
		goto INSN_182C59A25
        
		m_key += m_key
		local5 += 312
		local5 += constant22

		INSN_182C598AE:

		if ( == 0)
            goto INSN_182C59946
        endif
		  = local5.

		if (constant28 != 0)
            goto INSN_182C59946
        endif
		ulong local26 = 0
		 += 1

		INSN_182C59946:

		if (constant32 == 0)
            goto INSN_182C5996A
        endif
		  = object.

		INSN_182C5996A:
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets3 = m_tables.m_buckets
		  = object.
		 += 4
		ulong local30 = 0

		System.Threading.Thread.MemoryBarrier()
		  = object.
		System.Int32[] m_countPerLock = m_tables.m_countPerLock
		local28 += 1
		else
		 += 1

		INSN_182C59A50:
		local35 += 1
		endif
    

		if ( == 0)
        goto INSN_182C59AA0
    endif

		System.Threading.Monitor.Exit(object) //(Object obj)

		INSN_182C59AA0:

		if (local5 != 0)
        goto INSN_182C59B5E
    endif

		if (local35 == 0)
        goto INSN_182C59AEF
    endif

		if ( != 0)
        goto INSN_182C59AC7
    endif

		INSN_182C59AC7:

		if ( != 298)
        goto INSN_182C59AEF
    endif
		return local5

		INSN_182C59AEF:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean TryGetValue(TKey key, TValue& value)
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		System.Collections.Generic.IEqualityComparer`1<TKey> m_comparer = this.m_comparer
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets
		System.Object[] m_locks = m_tables.m_locks
		System.Int32 length = m_locks.Length
		System.Int32 length2 = m_buckets.Length

		this.GetBucketAndLockNo()
		ulong local11 = 0

		System.Threading.Thread.MemoryBarrier()
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets2 = m_tables.m_buckets
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets2[]

		if (node != 0)
		    System.Collections.Generic.IEqualityComparer`1<TKey> m_comparer2 = this.m_comparer

		    if (constant20 != 0)
                goto INSN_182C58624
            endif
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> m_next = node.m_next

		    if (m_next == 0)
		    endif
            
		    ulong local18 = 0
		    value. = local18
		    return local18

		    INSN_182C58624:
		    value. = constant2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void Clear()
		ulong local2 = 0

		this.AcquireAllLocks(local2) //(Int32& )
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] local3 = new StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[31]
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		System.Object[] m_locks = m_tables.m_locks
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables2 = this.m_tables
		System.Int32[] m_countPerLock = m_tables2.m_countPerLock
		System.Int32 length = m_countPerLock.Length
		System.Int32[] local9 = new System.Int32[length]
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> tables = new StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue>()

		tables..ctor(local3, m_locks, local9) //(Node[] , Object[] , Int32[] )
		this.m_tables = tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = tables.m_buckets
		System.Object[] m_locks2 = tables.m_locks
		System.Int32 length2 = m_buckets.Length
		System.Int32 1 = 1

		System.Int32 int32 = System.Math.Max(1, length2) //(Int32 val1, Int32 val2)
		this. = int32
		  = int32.
		  = length2.

		if (local3 == 0)
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.CopyTo(System.Collections.Generic.KeyValuePair`2<TKey,TValue>[] array, System.Int32 index)
		. = 18446744073709551614
		ulong local3 = 0

		if (array != 0)

		    this.AcquireAllLocks()
		    StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		    System.Object[] m_locks = m_tables.m_locks

		    if (local3 < m_locks.Length)
		        StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables2 = this.m_tables
		        System.Int32[] m_countPerLock = m_tables2.m_countPerLock
		        local3 += 1
		    endif
            
		    System.Int32 length = array.Length
		    length -= local3

		    this.CopyToPairs()
		      = local3.
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> local10 = array[0]

		    if (local9 != 0)
                goto INSN_182C53A10
            endif
		    return
		    throw new System.IndexOutOfRangeException()
		    ulong local13 = 0
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		      = local13.
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor("ConcurrentDictionary_ArrayNotLargeEnough") //(String message)
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182C53A10:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.Generic.KeyValuePair`2<TKey,TValue>[] ToArray()
		ulong local2 = 0

		this.AcquireAllLocks(local2) //(Int32& )
		System.Int64 local3 = 0xFFFFFFFF
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		System.Object[] m_locks = m_tables.m_locks

		if (local2 < m_locks.Length)
		    StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables2 = this.m_tables
		    System.Int32[] m_countPerLock = m_tables2.m_countPerLock
		    System.Int32 int32 = m_countPerLock[local2]
		    System.Int64 local9 = 0x80000000
		    local9 += int32
		    local2 += local9

		    if (local2 > local3)
                goto INSN_182C56B36
            endif
		    local2 += int32
		    System.Int64 local10 = 0x80000001
		    local10 += local2

		    if (local10 > local3)
                goto INSN_182C56B22
            endif
		    local2 += 1
		endif
        
		System.Collections.Generic.KeyValuePair`2<TKey,TValue>[] local11 = new System.Collections.Generic.KeyValuePair`2<TKey,TValue>[local2]
		ulong local12 = 0

		this.CopyToPairs(local11, local12) //(KeyValuePair`2[] , Int32 )
		  = local2.
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> local14 = local11[0]

		if (local13 != 0)
            goto INSN_182C56B64
        endif
		return local11
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		INSN_182C56B22:
		throw new System.OverflowException()

		INSN_182C56B36:
		throw new System.OverflowException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C56B64:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void CopyToPairs(System.Collections.Generic.KeyValuePair`2<TKey,TValue>[] array, System.Int32 index)
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets
		ulong local5 = 0
		System.Int32 length = m_buckets.Length

		if (local5 < length)
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets[local5]

		    if (node != 0)
		        ulong local10 = 0

		        [instruction error - managed method being called is null]
		         += constant5
		        index += 40
		        index += array
		        array.key = local10
		        StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> m_next = node.m_next
		        index += 1

		        if (m_next == 0)
		        endif
                
		        local5 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void CopyToEntries(System.Collections.DictionaryEntry[] array, System.Int32 index)
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets
		ulong local5 = 0
		System.Int32 length = m_buckets.Length

		if (local5 < length)
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets[local5]

		    if (node != 0)
		        TKey m_key = node.m_key
		        ulong local10 = 0

		        [instruction error - managed method being called is null]
		        index += 2
		        index += array
		        index.m_value = local10
		        StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> m_next = node.m_next
		        index += 1

		        if (m_next == 0)
		        endif
                
		        local5 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void CopyToObjects(System.Object[] array, System.Int32 index)
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets
		ulong local5 = 0
		System.Int32 length = m_buckets.Length

		if (local5 < length)
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets[local5]

		    if (node != 0)
		        ulong local10 = 0

		        [instruction error - managed method being called is null]
		        throw new System.IndexOutOfRangeException()
		        StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> m_next = node.m_next
		        index += 1

		        if (m_next == 0)
		        endif
                
		        local5 += 1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>> GetEnumerator()
		StunCore.Concurrency.ConcurrentDictionary`2/<GetEnumerator>d__66<TKey,TValue> enumeratorInstance = new StunCore.Concurrency.ConcurrentDictionary`2/<GetEnumerator>d__66<TKey,TValue>()
		ulong local2 = 0

		enumeratorInstance..ctor(local2) //(Int32 )
		enumeratorInstance. = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean TryAddInternal(TKey key, TValue value, System.Boolean updateIfExists, System.Boolean acquireLock, TValue& resultingValue)
		. = 18446744073709551614
		ulong local6 = 0
		System.Collections.Generic.IEqualityComparer`1<TKey> m_comparer = this.m_comparer

		if ( == 1)
		endif
        
		System.Int64 local8 = 1
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets
		System.Object[] m_locks = m_tables.m_locks
		  = local8.
		System.Int32 length = m_locks.Length
		System.Int32 length2 = m_buckets.Length

		if ( == 0)
            goto INSN_182C56CF0
        endif
		System.Object[] m_locks2 = m_tables.m_locks
		System.Object object = m_locks2[local6]

		System.Threading.Monitor.Enter(object) //(Object obj)

		INSN_182C56CF0:
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables2 = this.m_tables

		if (m_tables != m_tables2)
            goto INSN_182C57168
        endif
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets2 = m_tables.m_buckets
		ulong local23 = 0
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets2[local6]

		if (node != 0)
		    TKey m_key = node.m_key
		      = local6.
		      = object.

		    if ( == 1)
		    endif
            
		    ulong local26 = 0

		    if (local26 >= constant11)
                goto INSN_182C56DD7
            endif
		    local26 += local26
		    local26 += 1

		    INSN_182C56DD7:
		      = local26.

		    if (local26 != 0)
                goto INSN_182C56E2D
            endif
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> m_next = node.m_next
		endwhile
        
		goto INSN_182C5701A
        
		m_key += m_key
		local26 += 312
		local26 += 

		INSN_182C56E2D:

		if ( != 0)
            goto INSN_182C56E53
        endif

		INSN_182C56E53:
		  = local26.

		if ( != 1)
            goto INSN_182C56E74
        endif

		INSN_182C56E74:

		if ( == 4)
            goto INSN_182C56ED0
        endif
		  = local26.
		  = m_tables.

		if ( != 1)
            goto INSN_182C56E9E
        endif

		INSN_182C56E9E:

		if ( != 0)
            goto INSN_182C56ED0
        endif
		  = local26.
		  = m_tables.

		if ( != 1)
            goto INSN_182C56EC8
        endif

		INSN_182C56EC8:

		INSN_182C56ED0:
		  = local26.
		  = m_tables.

		if ( != 1)
            goto INSN_182C56EF1
        endif

		INSN_182C56EF1:
		  = m_tables.

		if (constant32 != 0)
            goto INSN_182C56FC1
        endif
		  = local26.
		  = m_tables.

		if ( != 1)
            goto INSN_182C56F31
        endif

		INSN_182C56F31:
		  = new ()
		  = local26.
		  = m_tables.

		if (node == 0)
            goto INSN_182C56F8B
        endif
		node.m_next = local26

		INSN_182C56F8B:
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets3 = m_tables.m_buckets
		throw new System.IndexOutOfRangeException()

		INSN_182C56FC1:
		m_buckets3.m_key = 0
		local6 += 1
		else
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets4 = m_tables.m_buckets
		  = local23.
		  = local6.
		  = object.
		  = new ()
		  = local6.
		System.Int32 32 = 32
		ulong local37 = 0

		System.Threading.Thread.MemoryBarrier()
		System.Int32[] m_countPerLock = m_tables.m_countPerLock
		  = local37.
		System.Int64 local39 = 0x80000001
		local39 += local6
		System.Int64 local40 = 0xFFFFFFFF

		if (local39 > local40)
            goto INSN_182C572F4
        endif
		System.Int32 1 = 1
		local37. = 1
		System.Int32[] m_countPerLock2 = m_tables.m_countPerLock
		System.Int32 int32 = m_countPerLock2[local6]
		System.Int64 local43 = 1
		local6 += 1

		INSN_182C57168:
		local6 += 1
		endif
    

		if ( == 0)
        goto INSN_182C571D5
    endif
		System.Object[] m_locks3 = m_tables.m_locks
		System.Object object2 = m_locks3[local6]

		System.Threading.Monitor.Exit(object2) //(Object obj)

		INSN_182C571D5:

		if (local6 != 0)
        goto INSN_182C5732D
    endif

		if (local6 == 0)
        goto INSN_182C57233
    endif
		System.Int32 -1 = 4294967295

		if ( != 13)
        goto INSN_182C5720B
    endif

		INSN_182C5720B:
		System.Int32 -1 = 4294967295

		if ( != 382)
        goto INSN_182C57233
    endif
		return local6

		INSN_182C57233:

		if ( == 0)
        goto INSN_182C57258
    endif
		  = local6.
		  = local40.

		INSN_182C57258:
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182C572F4:
		throw new System.OverflowException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		INSN_182C5732D:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void System.Collections.Generic.IDictionary<TKey,TValue>.Add(TKey key, TValue value)

		System.Boolean boolean = this.TryAdd(key, value) //(TKey , TValue )

		if (boolean != False)
		    return
		endif
        
		throw new System.NullReferenceException()

		System.String resource = this.GetResource("ConcurrentDictionary_KeyAlreadyExisted") //(String )
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(resource) //(String message)



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean System.Collections.Generic.IDictionary<TKey,TValue>.Remove(TKey key)

		System.Boolean boolean = this.TryRemove()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Add(System.Collections.Generic.KeyValuePair`2<TKey,TValue> keyValuePair)
		ulong local3 = 0

		if (local3 < local4)
		    local3 += local3

		    if (local3 == local4)
                goto INSN_182C5321B
            endif
		    local3 += 1
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE

		System.String playerId = base.PlayerId
		return

		INSN_182C5321B:
		 += constant1
		playerId += constant8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Contains(System.Collections.Generic.KeyValuePair`2<TKey,TValue> keyValuePair)

		System.Boolean boolean = this.TryGetValue()

		if (boolean == False)
		    return boolean
		endif
        

		System.Collections.Generic.EqualityComparer`1<TValue> default = System.Collections.Generic.EqualityComparer`1<TValue>.get_Default()

		System.Boolean boolean2 = default.Equals()
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Remove(System.Collections.Generic.KeyValuePair`2<TKey,TValue> keyValuePair)
		TValue value = keyValuePair.value
		return value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		System.String playerId = base.PlayerId
		return playerId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Boolean System.Collections.IDictionary.Contains(System.Object key)

		if (key != 0)

		    if (constant2 == 0)
		        return constant2
		    endif
            
		    local2 = key

		    System.Boolean boolean = this.ContainsKey(local2) //(TKey )
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("key") //(String paramName)



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.IDictionaryEnumerator System.Collections.IDictionary.GetEnumerator()
		StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator<TKey,TValue> dictionaryEnumerator = new StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator<TKey,TValue>()

		dictionaryEnumerator..ctor(this) //(ConcurrentDictionary`2 )
		return dictionaryEnumerator



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void System.Collections.IDictionary.Remove(System.Object key)

		if (key != 0)

		    if (constant2 != 0)
		        local3 = key

		        System.Boolean boolean = this.TryRemove()
		    endif
            
		    return
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("key") //(String paramName)



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void System.Collections.ICollection.CopyTo(System.Array array, System.Int32 index)
		ulong local4 = 0

		if (array != 0)

		    this.AcquireAllLocks(local4) //(Int32& )
		    StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		    System.Object[] m_locks = m_tables.m_locks

		    if (local4 < m_locks.Length)
		        System.Int32[] m_countPerLock = m_tables.m_countPerLock
		        local4 += 1
		    endwhile
            
		    goto INSN_182C54665
            

		    [instruction error - managed method being called is null]
		    local4 -= local4

		    if (constant20 != 0)
                goto INSN_182C544C1
            endif

		    if (constant20 != 0)
                goto INSN_182C5448E
            endif

		    if (constant20 == 0)
                goto INSN_182C54566
            endif

		    this.CopyToObjects()

		    INSN_182C5448E:

		    this.CopyToEntries()

		    INSN_182C544C1:

		    this.CopyToPairs()
		      = local4.
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (constant44 != 0)
                goto INSN_182C54670
            endif
		    return
		    throw new System.IndexOutOfRangeException()
		    ulong local14 = 0
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182C54566:
		    throw new System.NullReferenceException()
		      = local14.
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor("ConcurrentDictionary_ArrayIncorrectType", "array") //(String message, String paramName)
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    System.ArgumentException argumentException2 = new System.ArgumentException()

		    argumentException2..ctor("ConcurrentDictionary_ArrayNotLargeEnough") //(String message)
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182C54665:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182C54670:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void GrowTable(StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> tables)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local4 = 0
		System.Int32 1 = 1

		this.AcquireLocks(local4, 1, local2) //(Int32 , Int32 , Int32& )
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables

		if (tables == m_tables)
		    System.Int32[] m_countPerLock = tables.m_countPerLock

		    if (local2 < m_countPerLock.Length)
		        System.Int32[] m_countPerLock2 = tables.m_countPerLock
		        System.Int32 int32 = m_countPerLock2[local2]
		        local2 += int32
		        local2 += 1
		    endwhile
            
		    goto INSN_182C5134C
            
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = tables.m_buckets
		    System.Int32 length = m_buckets.Length
		    length += local4
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets2 = tables.m_buckets
		    System.Int32 length2 = m_buckets2.Length
		    System.Int64 local13 = 0x80000000
		    System.Int64 local14 = 0xFFFFFFFF

		    if (local13 > local14)
                goto INSN_182C5128D
            endif
		    System.Int64 local15 = 0x80000001
		    local2 += local15

		    if (local2 > local14)
                goto INSN_182C51279
            endif
		    local2 += 1
		      = local17 * local2
		     += constant19

		    if (local2 == local13)
                goto INSN_182C50E98
            endif
		    System.UInt64 local19 = (System.UInt64) local2 / 5
		    local19 += local19

		    if (local2 == local13)
                goto INSN_182C50E98
            endif
		     += local2
		    System.UInt64 local21 = (System.UInt64) local2 / 7
		    local21 += local21
		    System.Int64 local22 = local21 * 7

		    if (local2 == local22)
                goto INSN_182C50E98
            endif
		    System.Object[] m_locks = tables.m_locks
		      = local21.
		      = local22.
		    System.Int32 length3 = m_locks.Length
		    System.Object[] m_locks2 = tables.m_locks
		    System.Int32 length4 = m_locks2.Length

		    if (length4 >= 1024)
                goto INSN_182C50EE0
            endif
		    length4 += length4
		    System.Object[] local28 = new System.Object[length4]
		    System.Object[] m_locks3 = tables.m_locks
		    ulong local30 = 0
		    System.Int32 length5 = m_locks3.Length

		    System.Array.Copy(m_locks3, local28, length5) //(Array sourceArray, Array destinationArray, Int32 length)
		    System.Object[] m_locks4 = tables.m_locks
		    System.Int32 length6 = m_locks4.Length

		    if (length6 >= local28.Length)
                goto INSN_182C50ED8
            endif
		    System.Object object = new System.Object()

		    object..ctor()
		    throw new System.IndexOutOfRangeException()
		    length6 += 1
		endwhile
        
		goto INSN_182C512A7
        
		local2 += local30

		if (local2 > object)
            goto INSN_182C51265
        endif
		local2 += 2
		ulong local37 = 0
		System.Int64 local38 = 0x7FEFFFFF
		. = 2147483647

		INSN_182C50ED8:

		INSN_182C50EE0:
		  = local2.
		System.Object local39 = local28[16]

		if ( != 1)
            goto INSN_182C50F03
        endif

		INSN_182C50F03:
		  = new [0]
		System.Int32 length7 = local28.Length
		System.Int32[] local41 = new System.Int32[length7]
		ulong local42 = 0
		  = local38.

		if (local42 < local41)

		    while (local38 != 0)
		          = local38.
		        System.Int32 local43 = local41[20]
		          = local43.
		        System.Int32 length8 = local28.Length
		          = local2.
		          = local38.
		          = local38.
		          = local38.
		          = local38.

		        if ( == 1)
		        endif
                
		          = new ()
		          = local38.
		        throw new System.IndexOutOfRangeException()
		          = local2.
		        System.Int64 local48 = 0x80000001
		        local48 += local2
		        System.Int64 local49 = 0xFFFFFFFF

		        if (local48 > local49)
                    goto INSN_182C512ED
                endif
		        System.Int32 1 = 1
		        local2. = 1
		    endwhile
            
		    local37 += 1
		endwhile
        
		goto INSN_182C5132E
        
		  = local2.
		System.Int32 1 = 1

		System.Int32 int322 = System.Math.Max(1, 1) //(Int32 val1, Int32 val2)
		  = int322.

		if ("{il2cpp array field local41->}" != 1)
            goto INSN_182C5116D
        endif

		INSN_182C5116D:
		  = new ()
		  = int322.
		System.Int32 local52 = local41[18]
		int322.m_value = int322
		endif
    
		local2 += local2
		. = 2147483647
		  = local4.

		if (local2 != 0)
        goto INSN_182C51352
    endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182C51265:
		throw new System.OverflowException()

		INSN_182C51279:
		throw new System.OverflowException()

		INSN_182C5128D:
		throw new System.OverflowException()
		throw new System.NullReferenceException()

		INSN_182C512A7:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()

		INSN_182C512ED:
		throw new System.OverflowException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C5132E:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C5134C:
		throw new System.NullReferenceException()

		INSN_182C51352:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void GetBucketAndLockNo(System.Int32 hashcode, System.Int32& bucketNo, System.Int32& lockNo, System.Int32 bucketCount, System.Int32 lockCount)
		bucketNo.m_value = hashcode
		lockNo.m_value = hashcode
		return



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void AcquireAllLocks(System.Int32& locksAcquired)
		ulong local2 = 0
		System.Int32 1 = 1

		this.AcquireLocks(local2, 1, locksAcquired) //(Int32 , Int32 , Int32& )
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		System.Object[] m_locks = m_tables.m_locks
		System.Int32 length = m_locks.Length

		this.AcquireLocks(1, length, locksAcquired) //(Int32 , Int32 , Int32& )
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void AcquireLocks(System.Int32 fromInclusive, System.Int32 toExclusive, System.Int32& locksAcquired)
		ulong local5 = 0
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		System.Object[] m_locks = m_tables.m_locks

		if (fromInclusive < )
		    System.Object object = m_locks[fromInclusive]

		    System.Threading.Monitor.Enter(object) //(Object obj)
		    local5 += 1
		    local5 += 1

		    if ( != 0)
		    endif
            

		    if (local5 != 0)
                goto INSN_182C4D85C
            endif

		    if (local5 == 0)
                goto INSN_182C4D834
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182C4D834:
		    fromInclusive += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182C4D85C:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void ReleaseLocks(System.Int32 fromInclusive, System.Int32 toExclusive)

		if (fromInclusive < toExclusive)
		    StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		    System.Object[] m_locks = m_tables.m_locks
		    System.Object object = m_locks[fromInclusive]

		    System.Threading.Monitor.Exit(object) //(Object obj)
		    fromInclusive += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.ObjectModel.ReadOnlyCollection`1<TKey> GetKeys()
		. = 18446744073709551614
		ulong local1 = 0

		this.AcquireAllLocks()
		System.Collections.Generic.List`1<TKey> list = new System.Collections.Generic.List`1<TKey>()

		list..ctor()
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets

		if (local1 < m_buckets.Length)
		    StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables2 = this.m_tables
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets2 = m_tables2.m_buckets
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets2[local1]

		    while (node != 0)
		        TKey m_key = node.m_key

		        list.Add(m_key) //(T )
		    endwhile
            
		    local1 += 1
		endif
        
		System.Collections.ObjectModel.ReadOnlyCollection`1<TKey> readOnlyCollection = new System.Collections.ObjectModel.ReadOnlyCollection`1<TKey>()

		readOnlyCollection..ctor(list) //(IList`1 )
		  = local1.

		if (local11 != 0)
            goto INSN_182C4F0C3
        endif
		return readOnlyCollection
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C4F0C3:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Collections.ObjectModel.ReadOnlyCollection`1<TValue> GetValues()
		. = 18446744073709551614
		ulong local1 = 0

		this.AcquireAllLocks()
		System.Collections.Generic.List`1<TValue> list = new System.Collections.Generic.List`1<TValue>()

		list..ctor()
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets

		if (local1 < m_buckets.Length)
		    StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables2 = this.m_tables
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets2 = m_tables2.m_buckets
		    StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue> node = m_buckets2[local1]

		    while (node != 0)
		        TValue m_value = node.m_value

		        list.Add(m_value) //(T )
		    endwhile
            
		    local1 += 1
		endif
        
		System.Collections.ObjectModel.ReadOnlyCollection`1<TValue> readOnlyCollection = new System.Collections.ObjectModel.ReadOnlyCollection`1<TValue>()

		readOnlyCollection..ctor(list) //(IList`1 )
		  = local1.

		if (local11 != 0)
            goto INSN_182C4F984
        endif
		return readOnlyCollection
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C4F984:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.String GetResource(System.String key)
		return key



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void OnSerializing(System.Runtime.Serialization.StreamingContext context)
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> m_tables = this.m_tables

		System.Collections.Generic.KeyValuePair`2<TKey,TValue>[] keyValuePair = this.ToArray()
		this. = keyValuePair
		System.Object[] m_locks = m_tables.m_locks
		System.Int32 length = m_locks.Length
		this. = length
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] m_buckets = m_tables.m_buckets
		System.Int32 length2 = m_buckets.Length
		this. = length2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	System.Void OnDeserialized(System.Runtime.Serialization.StreamingContext context)
		  = this.
		  = this.
		StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] local2 = new StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[context]
		  = this.
		System.Int32[] local3 = new System.Int32[context]
		  = this.
		System.Object[] local4 = new System.Object[context]
		ulong local5 = 0
		ulong local6 = 0

		while (local5 < local4.Length)
		    System.Object object = new System.Object()

		    object..ctor()

		    if (object != 0)

		        if (object == 0)
                    goto INSN_182C52D5C
                endif
		    endif
            
		    local6 += 4
		    object. = object
		    local6 += 1
		    local5 = local6
		endwhile
        
		StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue> tables = new StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue>()

		tables..ctor(local2, local4, local3) //(Node[] , Object[] , Int32[] )
		this.m_tables = tables

		this.InitializeFromCollection()
		throw new System.NullReferenceException()

		INSN_182C52D5C:



	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2
	static System.Void .cctor()

		System.Boolean isValueWriteAtomic = StunCore.Concurrency.ConcurrentDictionary`2<TKey,TValue>.IsValueWriteAtomic()
		StunCore.Concurrency.ConcurrentDictionary`2.s_isValueWriteAtomic = isValueWriteAtomic
		return


