Type: SafeListSystem`1


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeListSystem`1
	System.Void .ctor(System.Int32 capacity)

		base..ctor()
		StunMetrics.Collections.ListSystem`1<T> listSystem = new StunMetrics.Collections.ListSystem`1<T>()

		listSystem..ctor(capacity) //(Int32 )
		this._ListSystem = listSystem
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this._ReadWriteLock = readerWriterLockSlim
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeListSystem`1
	StunMetrics.Collections.ListNodeId Add(StunMetrics.Collections.ListNodeId& toList, T value, System.Int32 order)
		ulong local5 = 0
		ulong local6 = 0
		System.Threading.ReaderWriterLockSlim _ReadWriteLock = this._ReadWriteLock

		StunMetrics.Utils.LockUtil/RWSlim/WriteLock writeLock = StunMetrics.Utils.LockUtil/RWSlim.EnterWriteLock(_ReadWriteLock) //(ReaderWriterLockSlim lock)
		StunMetrics.Collections.ListSystem`1<T> _ListSystem = this._ListSystem
		  = .
		  = local6.

		.Dispose()

		if (constant4 == 0)
		    return local10
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeListSystem`1
	System.Boolean RemoveList(StunMetrics.Collections.ListNodeId& list)
		System.Threading.ReaderWriterLockSlim _ReadWriteLock = this._ReadWriteLock

		StunMetrics.Utils.LockUtil/RWSlim/WriteLock writeLock = StunMetrics.Utils.LockUtil/RWSlim.EnterWriteLock(_ReadWriteLock) //(ReaderWriterLockSlim lock)
		StunMetrics.Collections.ListSystem`1<T> _ListSystem = this._ListSystem

		System.Boolean boolean = _ListSystem.RemoveList(list) //(ListNodeId& )

		.Dispose()

		if (constant5 == 0)
		    return boolean
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeListSystem`1
	StunMetrics.Collections.SafeEnumerator`2<T,StunMetrics.Collections.ListSystem`1/Enumerator<T>> GetEnumerator(StunMetrics.Collections.ListNodeId list)
		  = list.
		  = list.

		list.EnterReadLock()
		this. = 0
		this._ListSystem = 0
		this. = 0
		this. = 0
		return this
		throw new System.NullReferenceException()


