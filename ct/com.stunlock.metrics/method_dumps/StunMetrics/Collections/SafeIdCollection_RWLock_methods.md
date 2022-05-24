Type: SafeIdCollection_RWLock


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeIdCollection_RWLock
	System.Int32 get_Capacity()
		//UNKNOWN CLASS OFFSET READ HERE
		return constant1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeIdCollection_RWLock
	System.Void .ctor(System.Int32 capacity, System.Boolean resizable, System.Int32 minFreeIndices)
		this.InitialCapacity = capacity
		this._Resizable = resizable
		this._MinFreeIndices = minFreeIndices
		System.Byte[] local4 = new System.Byte[capacity]
		this._Generations = local4
		System.Collections.Generic.Queue`1<System.UInt32> queue = new System.Collections.Generic.Queue`1<System.UInt32>()

		queue..ctor(capacity) //(Int32 capacity)
		this._FreeIndices = queue
		System.Collections.Generic.List`1<System.UInt32> list = new System.Collections.Generic.List`1<System.UInt32>()

		list..ctor(capacity) //(Int32 capacity)
		this._UsedIndices = list
		ulong local7 = 0
		System.Collections.Generic.Queue`1<System.UInt32> _FreeIndices = this._FreeIndices

		_FreeIndices.Enqueue(local7) //(T item)
		local7 += 1
		endwhile
    
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this._Lock = readerWriterLockSlim
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeIdCollection_RWLock
	System.Boolean Get(System.UInt32& index, System.Byte& generation)
		ulong local5 = 0
		System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		if (_Lock != 0)

		    _Lock.EnterWriteLock()
		endif
        
		System.Collections.Generic.Queue`1<System.UInt32> _FreeIndices = this._FreeIndices
		System.Int32 _size = _FreeIndices._size

		if (this._Resizable == False)
            goto INSN_183F48857
        endif

		this.Resize()

		INSN_183F48857:
		index.m_value = local5
		ulong local11 = 0

		System.UInt32 uInt32 = this.Dequeue()
		index.m_value = uInt32
		generation.m_value = constant12

		if (constant12 != 0)
            goto INSN_183F488DB
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		 += 1
		generation.m_value = constant17

		INSN_183F488DB:
		  = local11.

		.Add()

		if (_Lock == 0)
            goto INSN_183F4892A
        endif

		_Lock.ExitWriteLock()

		INSN_183F4892A:

		if (local15 != 0)
            goto INSN_183F48983
        endif
		return local14
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F48983:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeIdCollection_RWLock
	System.Boolean Return(System.UInt32 index, System.Byte generation)

		if (generation != constant5)
		    System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		    if (_Lock != 0)

		        _Lock.EnterWriteLock()
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (index >= generation)
                goto INSN_183F48C98
            endif

		    if (generation != null)
                goto INSN_183F48C8E
            endif
		    generation += 1
		    index. = generation
		    System.Collections.Generic.Queue`1<System.UInt32> _FreeIndices = this._FreeIndices

		    _FreeIndices.Enqueue(index) //(T item)
		    System.Collections.Generic.List`1<System.UInt32> _UsedIndices = this._UsedIndices

		    System.Boolean boolean = _UsedIndices.Remove(index) //(T item)

		    INSN_183F48C8E:
		    ulong local12 = 0

		    INSN_183F48C98:
		    ulong local13 = 0

		    if (_Lock == 0)
                goto INSN_183F48CC0
            endif

		    _Lock.ExitWriteLock()

		    INSN_183F48CC0:

		    if (constant17 != 0)
                goto INSN_183F48D0B
            endif
		else
		    ulong local15 = 0
		endif
        
		return local15
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F48D0B:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeIdCollection_RWLock
	System.Boolean IsValid(System.UInt32 index, System.Byte generation)

		if (generation != constant1)
		    System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		    if (_Lock != 0)

		        _Lock.EnterReadLock()
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (index >= generation)
                goto INSN_183F48A1C
            endif
		    System.Boolean local8 =  == generation

		    INSN_183F48A1C:
		    ulong local9 = 0

		    if (_Lock == 0)
                goto INSN_183F48A3F
            endif

		    _Lock.ExitReadLock()

		    INSN_183F48A3F:

		    if (constant7 != 0)
                goto INSN_183F48A7C
            endif
		else
		    ulong local11 = 0
		endif
        
		return local11
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F48A7C:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeIdCollection_RWLock
	System.Void Resize()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Array.Resize<System.Byte>()

		if ( < 1)
		    System.Collections.Generic.Queue`1<System.UInt32> _FreeIndices = this._FreeIndices

		    _FreeIndices.Enqueue(1) //(T item)
		     += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeIdCollection_RWLock
	System.Void Clear()
		ulong local2 = 0
		ulong local3 = 0
		System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		if (_Lock != 0)

		    _Lock.EnterWriteLock()
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE

		System.Array.Clear()
		System.Collections.Generic.List`1<System.UInt32> _UsedIndices = this._UsedIndices

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_183F48654
        endif
		System.Collections.Generic.Queue`1<System.UInt32> _FreeIndices = this._FreeIndices

		_FreeIndices.Enqueue(local2) //(T item)

		INSN_183F48654:
		local3 += 1

		.Dispose()

		if (constant27 != 0)
            goto INSN_183F48758
        endif

		if (local3 == 0)
            goto INSN_183F486B0
        endif
		System.Int32 -1 = 4294967295

		INSN_183F486B0:
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		logError.Invoke("IdCollection.Clear() - FreeIndices.Count is not equal to _Generations.Length!") //(T obj)

		logError.Clear()

		if (_Lock == 0)
            goto INSN_183F48739
        endif

		_Lock.ExitWriteLock()

		INSN_183F48739:

		if (constant44 != 0)
            goto INSN_183F48781
        endif
		return
		throw new System.NullReferenceException()

		INSN_183F48758:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F48781:


