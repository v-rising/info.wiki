Type: Tables


	Generated Pseudocode:

	Declaring Type: StunCore.Concurrency.ConcurrentDictionary`2/Tables
	System.Void .ctor(StunCore.Concurrency.ConcurrentDictionary`2/Node<TKey,TValue>[] buckets, System.Object[] locks, System.Int32[] countPerLock)

		base..ctor()
		this.m_buckets = buckets
		this.m_locks = locks
		this.m_countPerLock = countPerLock
		throw new System.NullReferenceException()


