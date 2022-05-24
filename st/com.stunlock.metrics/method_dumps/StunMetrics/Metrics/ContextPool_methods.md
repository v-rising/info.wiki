Type: ContextPool


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.ContextPool
	StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> get_ContextListSystem()
		StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> ContextListSystem = this.<ContextListSystem>k__BackingField
		return ContextListSystem



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.ContextPool
	System.Void set_ContextListSystem(StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> value)
		this.<ContextListSystem>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.ContextPool
	System.Void .ctor(StunMetrics.Core.MetricPool dataPool, StunMetrics.MetricConfig config)
		ulong local3 = 0

		base..ctor()
		this._DataPool = dataPool
		StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> safeListSystem = new StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>()
		System.Int32 timerCapacity_SlidingWindow = config.TimerCapacity_SlidingWindow

		safeListSystem..ctor(timerCapacity_SlidingWindow) //(Int32 capacity)
		this.<ContextListSystem>k__BackingField = safeListSystem
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this.SnapshotContextLock = readerWriterLockSlim
		System.Collections.Generic.IEqualityComparer`1<T> comparerInstance = StunMetrics.Utils.EqualityHelper`1.ComparerInstance
		StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean> dictionaryPool = new StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean>()
		ulong local12 = 0

		dictionaryPool..ctor()
		this._Contexts = dictionaryPool

		StunShared.Optional`1<T> optional = StunShared.Optional`1.Empty()
		StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean> _Contexts = this._Contexts

		StunMetrics.DataId orAdd = .GetOrAdd(_Contexts, local12) //(TKey key, Boolean& added)
		System.Byte generation = orAdd.Generation
		this.BaseContext = 0
		this.BaseContext.ContextDefinition = local15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.ContextPool
	System.Boolean IsValid(StunMetrics.ContextId contextId)
		StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean> _Contexts = this._Contexts
		  = contextId.

		System.Boolean isValid = _Contexts.IsValid()
		return isValid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.ContextPool
	System.Void FillSnapshot(StunMetrics.Reporting.MetricSnapshot snapshot)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean> _Contexts = this._Contexts

		StunMetrics.Collections.SafeDictionary`2/SafeEnumerator<TKey,StunMetrics.DataId> enumerator = .GetEnumerator()
		  = enumerator.
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = .Current
		      = current.
		    System.Collections.Generic.Dictionary`2<StunMetrics.ContextId,StunMetrics.ContextDefinition> contexts = snapshot.Contexts

		    contexts.Add()
		endif
        

		.Dispose()

		if (local14 != 0)
            goto INSN_18258FF22
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18258FF22:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.ContextPool
	StunMetrics.DataId CreateRootContext(StunMetrics.ContextDefinition baseDefinition)
		  = baseDefinition.

		StunMetrics.DataId orAdd = .GetOrAdd()
		System.Byte generation = orAdd.Generation
		this. = generation
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.ContextPool
	StunMetrics.MetricContext GetOrAdd(StunMetrics.ContextDefinition definition)
		  = definition.

		StunMetrics.DataId orAdd = .GetOrAdd()
		System.Byte generation = orAdd.Generation
		this. = 0
		this. = generation
		this._DataPool = constant10
		return this
		throw new System.NullReferenceException()


