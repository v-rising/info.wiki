Type: DictionaryPool`2


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void .ctor(System.Int32 capacity, System.Boolean resizeable, System.Collections.Generic.IEqualityComparer`1<TKey> equalityComparer)

		if ( == 1)
		endif
        
		  = new ()
		  = this.
		  = capacity.
		  = this.
		  = capacity.

		System.Xml.XmlQualifiedName name = base.Name
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void .ctor(StunMetrics.Collections.ReferencePool`1<TValue> pool, System.Int32 dictionaryCapacity, System.Collections.Generic.IEqualityComparer`1<TKey> equalityComparer)

		base..ctor()
		this._Pool = pool
		StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool
		  = _Pool.
		this._PoolIsResizeable = _Pool
		  = _Pool.

		if ( == 1)
		endif
        
		  = new [dictionaryCapacity]
		this._Keys = _Pool

		if ( == 0)
            goto INSN_181FDE3B6
        endif
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this._ResizeKeysLock = readerWriterLockSlim

		INSN_181FDE3B6:
		  = readerWriterLockSlim.
		System.UInt32 numWriteUpgradeWaiters = readerWriterLockSlim.numWriteUpgradeWaiters

		if (equalityComparer == 0)
            goto INSN_181FDE42D
        endif

		if ( != 1)
            goto INSN_181FDE3DB
        endif

		INSN_181FDE3DB:
		  = new ()
		  = numWriteUpgradeWaiters.
		this._Dictionary = readerWriterLockSlim

		INSN_181FDE42D:
		  = new ()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	StunMetrics.DataId GetOrAdd(TKey key, System.Boolean& added)
		  = this.
		  = .
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Boolean TryGetId(TKey key, StunMetrics.DataId& dataId)
		StunMetrics.Collections.SafeDictionary`2<TKey,StunMetrics.DataId> _Dictionary = this._Dictionary

		System.Boolean boolean = _Dictionary.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	StunMetrics.DataId GetOrAdd(TKey key, TValue value, System.Boolean& added)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		  = .
		  = local4.
		  = .

		if (local4 == 0)
		      = .
		      = local4.
		      = this.
		      = local4.
		      = local4.

		    if ( != local5)
		          = .
		          = local4.
		          = local4.

		        [instruction error - managed method being called is null]

		        if (local7 == 0)
		              = .
		              = .
		        endif
                

		        if ( == local5)
                    goto INSN_181FD93DA
                endif
		          = .
		          = .

		        StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock()
		          = .
		        System.Int32 0 = 0
		        key. = constant21
		        local4 += 2
		        System.Int32 0 = 0
		        System.Int64 local16 = 1

		        .Dispose()

		        if (constant26 != 0)
                    goto INSN_181FD94AE
                endif

		        if (local16 == 0)
                    goto INSN_181FD93DA
                endif
		        System.UInt32 local18 = local16 - 1

		        if ( == 175)
                    goto INSN_181FD9426
                endif

		        INSN_181FD93DA:
		        System.Int32 0 = 0
		        local18. = constant21
		        local4 += 2
		        System.Int32 0 = 0

		        INSN_181FD9426:
		        return constant25
		    endif
            
		    ulong local20 = 0
		endif
        
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181FD94AE:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Boolean TryGetKey(StunMetrics.DataId id, TKey& key)
		. = 18446744073709551614
		ulong local3 = 0
		StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool
		System.Byte generation = id.Generation

		System.Boolean isValid = _Pool.IsValid()

		if (isValid != False)

		    if ( != local3)
		        System.Threading.ReaderWriterLockSlim _ResizeKeysLock = this._ResizeKeysLock

		        StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeKeysLock) //(ReaderWriterLockSlim lock)
		        TKey[] _Keys = this._Keys
		        TKey tKey = _Keys[]
		        key. = tKey

		        .Dispose()

		        if (constant13 != 0)
                    goto INSN_181FDA682
                endif

		        if (local14 != 0)
		            System.UInt32 local16 = local14 - 1

		            if ( == 105)
                        goto INSN_181FDA63F
                    endif
		        endif
                
		        TKey[] _Keys2 = this._Keys
		        TKey tKey2 = _Keys2[]
		        key. = tKey2

		        INSN_181FDA63F:
		        return True
		    endif
            
		    ulong local20 = 0
		    key. = local20
		    key. = local20
		    key. = local20
		    return local20
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()

		    INSN_181FDA682:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void VerifySize()
		ulong local2 = 0
		System.Threading.ReaderWriterLockSlim _ResizeKeysLock = this._ResizeKeysLock

		StunMetrics.Utils.LockUtil/RWSlim/WriteLock writeLock = StunMetrics.Utils.LockUtil/RWSlim.EnterWriteLock(_ResizeKeysLock) //(ReaderWriterLockSlim lock)
		StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool

		System.Int32 capacity = _Pool.get_Capacity()
		TKey[] _Keys = this._Keys

		if (capacity > _Keys.Length)
		    System.Action`1<System.String> logWarning = StunMetrics.MetricsLogger.LogWarning
		    System.Int32 8 = 8
		    System.String[] local10 = new System.String[0]

		    if ("DictionaryPool<" != 0)

		        if ("DictionaryPool<" == 0)
                    goto INSN_181FDCC86
                endif
		    endif
            
		    local10[0] = "DictionaryPool<"

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.String name = typeFromHandle.Name

		    if (name == 0)
                goto INSN_181FDC9D9
            endif

		    if (name == 0)
                goto INSN_181FDCCA5
            endif

		    INSN_181FDC9D9:
		    local10[1] = name

		    if (", " == 0)
                goto INSN_181FDCA1D
            endif

		    if (", " == 0)
                goto INSN_181FDCCC3
            endif

		    INSN_181FDCA1D:
		    local10[2] = ", "

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle()

		    System.String name2 = typeFromHandle2.Name

		    if (name2 == 0)
                goto INSN_181FDCA8B
            endif

		    if (name2 == 0)
                goto INSN_181FDCCE1
            endif

		    INSN_181FDCA8B:
		    local10[3] = name2

		    if ("> reached maximum Capacity, resizing " == 0)
                goto INSN_181FDCACF
            endif

		    if ("> reached maximum Capacity, resizing " == 0)
                goto INSN_181FDCCFF
            endif

		    INSN_181FDCACF:
		    local10[4] = "> reached maximum Capacity, resizing "
		    TKey[] _Keys2 = this._Keys
		    System.Int32 length = _Keys2.Length

		    System.String string = .ToString()

		    if (string == 0)
                goto INSN_181FDCB28
            endif

		    if (string == 0)
                goto INSN_181FDCD1D
            endif

		    INSN_181FDCB28:
		    local10[5] = string

		    if (" => " == 0)
                goto INSN_181FDCB6C
            endif

		    if (" => " == 0)
                goto INSN_181FDCD3B
            endif

		    INSN_181FDCB6C:
		    local10[6] = " => "
		    StunMetrics.Collections.ReferencePool`1<TValue> _Pool2 = this._Pool

		    System.Int32 capacity2 = _Pool2.get_Capacity()

		    System.String string2 = .ToString()

		    if (string2 == 0)
                goto INSN_181FDCBD6
            endif

		    if (string2 == 0)
                goto INSN_181FDCD59
            endif

		    INSN_181FDCBD6:
		    local10[7] = string2

		    System.String string3 = System.String.Concat(local10) //(String[] values)

		    logWarning.Invoke(string3) //(T obj)
		    StunMetrics.Collections.ReferencePool`1<TValue> _Pool3 = this._Pool

		    System.Int32 capacity3 = _Pool3.get_Capacity()

		    System.Array.Resize()
		endif
        

		.Dispose()

		if (constant103 != 0)
            goto INSN_181FDCDA5
        endif
		return

		INSN_181FDCC86:
		throw new System.IndexOutOfRangeException()

		INSN_181FDCCA5:
		throw new System.IndexOutOfRangeException()

		INSN_181FDCCC3:
		throw new System.IndexOutOfRangeException()

		INSN_181FDCCE1:
		throw new System.IndexOutOfRangeException()

		INSN_181FDCCFF:
		throw new System.IndexOutOfRangeException()

		INSN_181FDCD1D:
		throw new System.IndexOutOfRangeException()

		INSN_181FDCD3B:
		throw new System.IndexOutOfRangeException()

		INSN_181FDCD59:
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

		INSN_181FDCDA5:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Boolean IsValid(StunMetrics.DataId id)
		StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool
		System.Byte generation = id.Generation

		System.Boolean isValid = _Pool.IsValid()
		return isValid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void Return(StunMetrics.DataId id)
		ulong local2 = 0
		System.Byte generation = id.Generation

		System.Boolean boolean = this.TryGetKey()

		if (boolean != False)

		    this.Return(local2) //(TKey )
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void Return(TKey key)
		ulong local2 = 0
		StunMetrics.Collections.SafeDictionary`2<TKey,StunMetrics.DataId> _Dictionary = this._Dictionary

		System.Boolean boolean = _Dictionary.TryGetValue()

		if (boolean != False)
		    StunMetrics.Collections.SafeDictionary`2<TKey,StunMetrics.DataId> _Dictionary2 = this._Dictionary

		    System.Boolean boolean2 = _Dictionary2.Remove()
		    StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool

		    _Pool.Return()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`1<TValue> doRef)
		StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool
		System.Byte generation = key.Generation

		_Pool.Do()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`2<TValue,T1> doRef, T1 param1)
		StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool
		System.Byte generation = key.Generation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`4<TValue,T1,T2,T3> doRef, T1 param1, T2 param2, T3 param3)
		StunMetrics.Collections.ReferencePool`1<TValue> _Pool = this._Pool
		  = .
		System.Byte generation = key.Generation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	StunMetrics.Collections.SafeDictionary`2/SafeEnumerator<TKey,StunMetrics.DataId> GetEnumerator()
		this. = 
		this._ResizeKeysLock = 
		this._Pool = 
		this._PoolIsResizeable = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`2<TValue,TResult> refFunc)
		  = key.
		  = refFunc.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		this. = 
		this._ResizeKeysLock = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`3<TValue,T1,TResult> refFunc, T1 param1)
		  = key.
		  = refFunc.
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`4<TValue,T1,T2,TResult> refFunc, T1 param1, T2 param2)
		  = key.
		  = refFunc.
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.DictionaryPool`2
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`5<TValue,T1,T2,T3,TResult> refFunc, T1 param1, T2 param2, T3 param3)
		  = key.
		  = refFunc.
		this. = 
		this._ResizeKeysLock = 
		this._Pool = 
		return this
		throw new System.NullReferenceException()


