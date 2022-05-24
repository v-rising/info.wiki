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
            goto INSN_18259EFB7
        endif

		this.Resize()

		INSN_18259EFB7:
		index.m_value = local5
		ulong local11 = 0

		System.UInt32 uInt32 = this.Dequeue()
		index.m_value = uInt32
		generation.m_value = constant12

		if (constant12 != 0)
            goto INSN_18259F03B
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		 += 1
		generation.m_value = constant17

		INSN_18259F03B:
		  = local11.

		.Add()

		if (_Lock == 0)
            goto INSN_18259F08A
        endif

		_Lock.ExitWriteLock()

		INSN_18259F08A:

		if (local15 != 0)
            goto INSN_18259F0E3
        endif
		return local14
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18259F0E3:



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
                goto INSN_18259F3F8
            endif

		    if (generation != null)
                goto INSN_18259F3EE
            endif
		    generation += 1
		    index. = generation
		    System.Collections.Generic.Queue`1<System.UInt32> _FreeIndices = this._FreeIndices

		    _FreeIndices.Enqueue(index) //(T item)
		    System.Collections.Generic.List`1<System.UInt32> _UsedIndices = this._UsedIndices

		    System.Boolean boolean = _UsedIndices.Remove(index) //(T item)

		    INSN_18259F3EE:
		    ulong local12 = 0

		    INSN_18259F3F8:
		    ulong local13 = 0

		    if (_Lock == 0)
                goto INSN_18259F420
            endif

		    _Lock.ExitWriteLock()

		    INSN_18259F420:

		    if (constant17 != 0)
                goto INSN_18259F46B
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

		INSN_18259F46B:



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
                goto INSN_18259F17C
            endif
		    System.Boolean local8 =  == generation

		    INSN_18259F17C:
		    ulong local9 = 0

		    if (_Lock == 0)
                goto INSN_18259F19F
            endif

		    _Lock.ExitReadLock()

		    INSN_18259F19F:

		    if (constant7 != 0)
                goto INSN_18259F1DC
            endif
		else
		    ulong local11 = 0
		endif
        
		return local11
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18259F1DC:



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
            goto INSN_18259EDB4
        endif
		System.Collections.Generic.Queue`1<System.UInt32> _FreeIndices = this._FreeIndices

		_FreeIndices.Enqueue(local2) //(T item)

		INSN_18259EDB4:
		local3 += 1

		.Dispose()

		if (constant27 != 0)
            goto INSN_18259EEB8
        endif

		if (local3 == 0)
            goto INSN_18259EE10
        endif
		System.Int32 -1 = 4294967295

		INSN_18259EE10:
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		logError.Invoke("IdCollection.Clear() - FreeIndices.Count is not equal to _Generations.Length!") //(T obj)

		logError.Clear()

		if (_Lock == 0)
            goto INSN_18259EE99
        endif

		_Lock.ExitWriteLock()

		INSN_18259EE99:

		if (constant44 != 0)
            goto INSN_18259EEE1
        endif
		return
		throw new System.NullReferenceException()

		INSN_18259EEB8:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18259EEE1:


