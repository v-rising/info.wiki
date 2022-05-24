Type: SafeDictionary`2


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	System.Void .ctor(System.Int32 capacity)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	System.Void .ctor(System.Int32 capacity, System.Collections.Generic.IEqualityComparer`1<TKey> equalityCompararer)
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this._Lock = readerWriterLockSlim

		base..ctor()

		if (equalityCompararer != 0)
		    System.Collections.Generic.Dictionary`2<TKey,TValue> dictionary = new System.Collections.Generic.Dictionary`2<TKey,TValue>()

		    dictionary..ctor(capacity, equalityCompararer) //(Int32 , IEqualityComparer`1 )
		else
		    System.Collections.Generic.Dictionary`2<TKey,TValue> dictionary2 = new System.Collections.Generic.Dictionary`2<TKey,TValue>()

		    dictionary2..ctor(capacity) //(Int32 )
		endif
        
		this._Dictionary = dictionary2



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	System.Boolean Remove(TKey key)
		System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		StunMetrics.Utils.LockUtil/RWSlim/WriteLock writeLock = StunMetrics.Utils.LockUtil/RWSlim.EnterWriteLock(_Lock) //(ReaderWriterLockSlim lock)
		System.Collections.Generic.Dictionary`2<TKey,TValue> _Dictionary = this._Dictionary

		System.Boolean boolean = _Dictionary.Remove()

		.Dispose()

		if (constant7 == 0)
		    return boolean
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	System.Boolean TryGetValue(TKey key, TValue& value)
		System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_Lock) //(ReaderWriterLockSlim lock)
		System.Collections.Generic.Dictionary`2<TKey,TValue> _Dictionary = this._Dictionary

		System.Boolean boolean = _Dictionary.TryGetValue()

		.Dispose()

		if (constant7 == 0)
		    return boolean
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	System.Void set_Item(TKey key, TValue value)
		. = 18446744073709551614
		System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		StunMetrics.Utils.LockUtil/RWSlim/WriteLock writeLock = StunMetrics.Utils.LockUtil/RWSlim.EnterWriteLock(_Lock) //(ReaderWriterLockSlim lock)
		System.Collections.Generic.Dictionary`2<TKey,TValue> _Dictionary = this._Dictionary
		  = .

		_Dictionary.set_Item()

		.Dispose()

		if (constant8 == 0)
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	TValue GetOrAdd(TKey key, TValue value)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		  = .

		StunMetrics.Utils.LockUtil/RWSlim/UpgradeableReadLock upgradeableReadLock = StunMetrics.Utils.LockUtil/RWSlim.EnterUpgradeableReadLock()
		  = .
		  = upgradeableReadLock.
		  = local5.

		if (upgradeableReadLock == 0)
		    ulong local8 = 0
		      = .

		    StunMetrics.Utils.LockUtil/RWSlim/WriteLock writeLock = StunMetrics.Utils.LockUtil/RWSlim.EnterWriteLock()
		      = .
		      = writeLock.
		      = local8.

		    .Dispose()

		    if (constant13 != 0)
                goto INSN_184DD3F57
            endif

		    if (local12 != 0)
		        System.UInt32 local14 = local12 - 1

		        if ( == 89)
		        else
		        else
		        endif
                

		        .Dispose()

		        if (constant19 != 0)
                    goto INSN_184DD3F67
                endif
		        return constant18
		        throw new System.NullReferenceException()

		        INSN_184DD3F57:
		        throw new System.NullReferenceException()

		        INSN_184DD3F67:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	StunMetrics.Collections.SafeDictionary`2/SafeEnumerator<TKey,TValue> GetEnumerator()

		this.EnterReadLock()
		  = this.
		this. = 0
		this._Lock = 0
		this. = 0
		this. = 0
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeDictionary`2
	System.Void Finalize()
		System.Threading.ReaderWriterLockSlim _Lock = this._Lock

		_Lock.Dispose()

		[instruction error - managed method being called is null]

		if (constant3 == 0)
		    return
		    throw new System.NullReferenceException()
		endif
        


