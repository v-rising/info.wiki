Type: MetricDictionary`4


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T> get_ActiveMetrics()
		StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T> ActiveMetrics = this.<ActiveMetrics>k__BackingField
		return ActiveMetrics



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void set_ActiveMetrics(StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T> value)
		this.<ActiveMetrics>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	StunMetrics.Collections.ReferencePool`1<T> get_Pool()
		StunMetrics.Collections.ReferencePool`1<T> Pool = this.<Pool>k__BackingField
		return Pool



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void set_Pool(StunMetrics.Collections.ReferencePool`1<T> value)
		this.<Pool>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId> get_ContextLists()
		StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId> ContextLists = this.<ContextLists>k__BackingField
		return ContextLists



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void set_ContextLists(StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId> value)
		this.<ContextLists>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void .ctor(StunMetrics.Core.MetricPool dataPool, System.Int32 capacity)

		base..ctor()
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this._ContextLock = readerWriterLockSlim
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim2 = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim2..ctor()
		this._SyncMetricIdLock = readerWriterLockSlim2
		this._DataPool = dataPool
		StunMetrics.Collections.ReferencePool`1<T> referencePool = new StunMetrics.Collections.ReferencePool`1<T>()
		ulong local9 = 0
		ulong local10 = 0

		referencePool..ctor(capacity, local10, local9) //(Int32 , Boolean , Boolean )

		this.set_Pool(referencePool) //(ReferencePool`1 )

		StunMetrics.Collections.ReferencePool`1<T> pool = this.get_Pool()
		System.Collections.Generic.IEqualityComparer`1<StunMetrics.Metrics.MetricId> equalityComparer = StunMetrics.Metrics.MetricId.EqualityComparer
		StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T> dictionaryPool = new StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T>()

		dictionaryPool..ctor(pool, capacity, equalityComparer) //(ReferencePool`1 , Int32 , IEqualityComparer`1 )

		this.set_ActiveMetrics(dictionaryPool) //(DictionaryPool`2 )
		System.Collections.Generic.IEqualityComparer`1<T> comparerInstance = StunMetrics.Utils.EqualityHelper`1.ComparerInstance
		StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId> safeDictionary = new StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId>()

		safeDictionary..ctor(capacity, comparerInstance) //(Int32 capacity, IEqualityComparer`1 equalityCompararer)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	StunMetrics.DataId GetOrAdd(StunMetrics.Metrics.FullMetricId`1<TDef> key)
		. = 0



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	StunMetrics.DataId GetOrAdd(StunMetrics.Metrics.FullMetricId`1<TDef> key, System.Boolean& added)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	StunMetrics.DataId GetOrAdd_Internal(StunMetrics.Metrics.FullMetricId`1<TDef> metricId, System.Boolean& added)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		  = local3.
		  = this.
		  = added.



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void MetricAdded(StunMetrics.Metrics.FullMetricId`1<TDef> metricId, StunMetrics.DataId metricDataId)
		ulong local4 = 0
		ulong local5 = 0
		System.Threading.ReaderWriterLockSlim local6 = this._ContextLock

		StunMetrics.Utils.LockUtil/RWSlim/ReadLock local7 = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(local6) //(ReaderWriterLockSlim lock)
		System.Byte local8 = metricDataId.Generation



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void AddMetricToContextList(StunMetrics.Metrics.FullMetricId`1<TDef> metricId, StunMetrics.DataId metricDataId)

		StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId> contextLists = this.get_ContextLists()

		[instruction error - managed method being called is null]
		  = contextLists.

		System.Boolean boolean = contextLists.TryGetValue()

		if (boolean == False)
		    ulong local6 = 0

		    [instruction error - managed method being called is null]
		endif
        
		StunMetrics.Core.MetricPool _DataPool = this._DataPool
		StunMetrics.Metrics.ContextPool contextPool = _DataPool.ContextPool
		StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> ContextListSystem = contextPool.<ContextListSystem>k__BackingField
		System.Byte generation = metricDataId.Generation

		StunMetrics.Collections.ListNodeId listNodeId = ContextListSystem.Add()

		if (boolean != False)
            goto INSN_1837B1D3A
        endif

		StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId> contextLists2 = this.get_ContextLists()

		[instruction error - managed method being called is null]
		  = contextLists2.

		contextLists2.set_Item()

		INSN_1837B1D3A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void FillSnapshot(StunMetrics.Reporting.MetricSnapshot snapshot)
		ulong local3 = 0
		ulong local4 = 0
		System.Threading.ReaderWriterLockSlim _SyncMetricIdLock = this._SyncMetricIdLock

		StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_SyncMetricIdLock) //(ReaderWriterLockSlim lock)

		StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T> activeMetrics = this.get_ActiveMetrics()

		StunMetrics.Collections.SafeDictionary`2/SafeEnumerator<StunMetrics.Metrics.MetricId,StunMetrics.DataId> enumerator = .GetEnumerator()
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = .Current
		      = current.

		    StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T> activeMetrics2 = this.get_ActiveMetrics()
		      = .

		    TResult tResult = .Get()
		      = .

		    StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T> activeMetrics3 = this.get_ActiveMetrics()
		      = .
		    StunMetrics.Core.MetricPool _DataPool = this._DataPool

		    TResult tResult2 = .Get()

		    .StunMetrics.Reporting.IProcessableSnapshot<StunMetrics.Metrics.CounterDefinition,StunMetrics.Reporting.CounterSnapshot>.PostLockProcessAndAddToSnapshot()
		endif
        
		local4 += 1
		ulong local28 = 0

		if (local28 >= MoveNext)
            goto INSN_1837B31D6
        endif
		local28 += local28
		local28 += 1

		INSN_1837B31D6:
		  = local28.

		if (constant78 != 0)
            goto INSN_1837B326C
        endif
		 += constant83
		local28 += 312
		local28 += SafeEnumerator

		if (local4 == 0)
            goto INSN_1837B3232
        endif
		System.Int32 -1 = 4294967295

		if ( != 150)
            goto INSN_1837B3232
        endif

		INSN_1837B3232:

		.Dispose()

		if (constant88 != 0)
            goto INSN_1837B327C
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1837B326C:
		throw new System.NullReferenceException()

		INSN_1837B327C:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void Do(StunMetrics.DataId id, StunMetrics.Collections.RefActionDelegate`2<T,T1> doRef, T1 param1)
		  = .
		System.Byte generation = id.Generation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void Do(StunMetrics.DataId id, StunMetrics.Collections.RefActionDelegate`3<T,T1,T2> doRef, T1 param1, T2 param2)
		System.Byte generation = id.Generation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDictionary`4
	System.Void Do(StunMetrics.DataId id, StunMetrics.Collections.RefActionDelegate`4<T,T1,T2,T3> doRef, T1 param1, T2 param2, T3 param3)
		System.Byte generation = id.Generation
		return
		throw new System.NullReferenceException()


