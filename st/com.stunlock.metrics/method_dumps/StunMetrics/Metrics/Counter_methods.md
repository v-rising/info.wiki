Type: Counter


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Counter
	StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition> get_MetricId()
		this._SetItemsRootNode = 
		this.<MetricId>k__BackingField = 
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Counter
	System.Void set_MetricId(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition> value)
		  = value.
		this.<MetricId>k__BackingField = constant1
		ulong local2 = 0



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Counter
	System.Void Reset(StunMetrics.Core.MetricPool dataPool)
		this._Counter = 0
		StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition,StunMetrics.Metrics.Counter/SetItem> CounterSetItemPool = dataPool.<CounterSetItemPool>k__BackingField
		StunMetrics.Collections.RefActionDelegate`1<StunMetrics.Metrics.Counter/SetItem> reset = StunMetrics.Metrics.Counter/SetItem/RefDelegates.Reset

		CounterSetItemPool.ForEach()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Counter
	System.Void Initialize(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition> metricId, StunMetrics.DataId metricDataId, StunMetrics.Core.MetricPool dataPool)
		  = metricId.
		this.<MetricId>k__BackingField = constant1
		ulong local4 = 0



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Counter
	StunMetrics.Reporting.CounterSnapshot CreateSnapshot(StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		ulong local4 = 0
		ulong local5 = 0
		  = dataPool.

		if (il2cppMethodInfo != 0)
		      = snapshot.

		    StunMetrics.Collections.SafeEnumerator`2<StunMetrics.DataId,StunMetrics.Collections.ListSystem`1/Enumerator<StunMetrics.DataId>> listEnumerator = .GetListEnumerator(local5) //(ListNodeId startNode)
		      = listEnumerator.
		      = listEnumerator.
		    System.Threading.ReaderWriterLockSlim _ReadWriteLock = listEnumerator._ReadWriteLock

		    StunMetrics.Collections.SafeEnumerator`2<TValue,TEnumerator> enumerator = .GetEnumerator()
		      = enumerator.
		      = enumerator.
		      = enumerator.

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        TValue current = .Current
		          = snapshot.
		          = .
		        StunMetrics.Collections.RefFuncDelegate`3<StunMetrics.Metrics.Counter/SetItem,System.Int64,StunMetrics.Reporting.CounterSnapshot/SetItem> getSnapshot = StunMetrics.Metrics.Counter/SetItem/RefDelegates.GetSnapshot

		        System.Int64 int64 = .Get<System.Int64, StunMetrics.Reporting.CounterSnapshot/SetItem>()

		        il2cppMethodInfo.AddCounterSetItem()
		    endif
            

		    .Dispose()

		    if (local20 != 0)
                goto INSN_182590E6C
            endif
		endif
        

		StunShared.Optional`1<T> optional = StunShared.Optional`1.op_Implicit()
		this. = local5
		this._SetItemsRootNode = 
		  = optional.
		this.<MetricId>k__BackingField = optional
		return this
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182590E6C:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Counter
	System.Void Dispose(StunMetrics.Core.MetricPool dataPool)
		StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition,StunMetrics.Metrics.Counter/SetItem> CounterSetItemPool = dataPool.<CounterSetItemPool>k__BackingField

		CounterSetItemPool.ReturnList()
		return
		throw new System.NullReferenceException()


