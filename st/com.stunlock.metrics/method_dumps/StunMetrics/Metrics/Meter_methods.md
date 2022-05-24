Type: Meter


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	static System.Int64 GetCurrentNanoSeconds()
		StunMetrics.Utils.Clock default = StunMetrics.Utils.Clock.Default

		System.Int64 nanoseconds = default.Nanoseconds
		return nanoseconds
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition> get_MetricId()
		this._SetItemsRootNode = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	System.Void set_MetricId(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition> value)
		  = value.
		this.<MetricId>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	System.Void Initialize(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition> metricId, StunMetrics.DataId metricDataId, StunMetrics.Core.MetricPool dataPool)
		System.Byte local4 = metricDataId.Generation
		this._MetricDataId.Generation = local4
		ulong local5 = 0

		StunMetrics.DataId local6 = .RegisterMeterTickTimer()
		  = metricId.
		ulong local7 = 0
		System.Byte local8 = local6.Generation
		this._TickTimerId.Generation = local8
		this.<MetricId>k__BackingField = constant5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	System.Void Dispose(StunMetrics.Core.MetricPool dataPool)
		StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition,StunMetrics.Metrics.Meter/SetItem> MeterSetItemPool = dataPool.<MeterSetItemPool>k__BackingField

		MeterSetItemPool.ReturnList()
		System.Byte generation = this._TickTimerId.Generation
		StunMetrics.Core.TimerQueue`1<StunMetrics.DataId> TimerQueue = dataPool.<TimerQueue>k__BackingField

		TimerQueue.Dequeue()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	StunMetrics.Reporting.MeterSnapshot CreateSnapshot(StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Int64 currentNanoSeconds = StunMetrics.Metrics.Meter.GetCurrentNanoSeconds()
		StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> ListSystem = dataPool.<ListSystem>k__BackingField
		StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition,StunMetrics.Metrics.Counter/SetItem> CounterSetItemPool = dataPool.<CounterSetItemPool>k__BackingField
		StunMetrics.Core.TimerQueue`1<StunMetrics.DataId> TimerQueue = dataPool.<TimerQueue>k__BackingField

		StunMetrics.Reporting.MeterSnapshot/Data snapshotData = .GetSnapshotData()
		System.Double oneMinuteRate = snapshotData.OneMinuteRate

		if (il2cppMethodInfo != 0)
		      = snapshot.

		    StunMetrics.Collections.SafeEnumerator`2<StunMetrics.DataId,StunMetrics.Collections.ListSystem`1/Enumerator<StunMetrics.DataId>> listEnumerator = .GetListEnumerator(local4) //(ListNodeId startNode)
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
		        StunMetrics.Collections.RefFuncDelegate`5<StunMetrics.Metrics.Meter/SetItem,StunMetrics.TimeUnit,System.Int64,System.Double,StunMetrics.Reporting.MeterSnapshot/SetItem> getSnapshot = StunMetrics.Metrics.Meter/SetItem/RefDelegates.GetSnapshot
		        StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Counter/SetItem/Definition,StunMetrics.Metrics.Counter/SetItem> CounterSetItemPool2 = dataPool.<CounterSetItemPool>k__BackingField

		        StunMetrics.TimeUnit timeUnit = .Get<StunMetrics.TimeUnit, System.Int64, System.Double, StunMetrics.Reporting.MeterSnapshot/SetItem>()
		          = timeUnit.
		          = timeUnit.

		        il2cppMethodInfo.AddSubMeter()
		    endif
            

		    .Dispose()

		    if (local4 != 0)
                goto INSN_182595BE8
            endif
		endif
        

		StunShared.Optional`1<T> optional = StunShared.Optional`1.op_Implicit()
		this. = local4
		this._SetItemsRootNode = constant12
		this. = oneMinuteRate
		  = optional.
		this._Wrapper._FiveMinuteRate = optional
		return this
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182595BE8:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	System.Void Mark(System.Int64 count)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	System.Void Mark(StunMetrics.Core.MetricPool dataPool, System.String item, System.Int64 count)
		StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition> local4 = this.<MetricId>k__BackingField



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	StunMetrics.DataId GetOrAddSubMeter(StunMetrics.Core.MetricPool dataPool, StunMetrics.Metrics.Meter/SetItem/Definition definition)
		  = definition.

		StunMetrics.DataId orAdd = .GetOrAdd()
		System.Byte generation = orAdd.Generation

		if ( != 0)
		      = definition.
		    StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter/SetItem,StunMetrics.Metrics.Meter/SetItem/Definition> initialize = StunMetrics.Metrics.Meter/SetItem/RefDelegates.Initialize

		    definition.Do<StunMetrics.Metrics.Meter/SetItem/Definition>()
		endif
        
		this._Wrapper = generation
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	System.Void Tick(StunMetrics.Core.MetricPool dataPool)

		.Tick()
		StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition,StunMetrics.Metrics.Meter/SetItem> MeterSetItemPool = dataPool.<MeterSetItemPool>k__BackingField
		StunMetrics.Collections.RefActionDelegate`1<StunMetrics.Metrics.Meter/SetItem> tick = StunMetrics.Metrics.Meter/SetItem/RefDelegates.Tick

		MeterSetItemPool.ForEach()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter
	System.Void Reset(StunMetrics.Core.MetricPool dataPool)
		System.Byte generation = this._TickTimerId.Generation
		StunMetrics.Core.TimerQueue`1<StunMetrics.DataId> TimerQueue = dataPool.<TimerQueue>k__BackingField

		TimerQueue.Dequeue()
		System.Byte generation2 = this._MetricDataId.Generation

		StunMetrics.DataId dataId = .RegisterMeterTickTimer()
		ulong local7 = 0
		System.Byte generation3 = dataId.Generation
		this._TickTimerId.Generation = generation3

		System.Int64 currentNanoSeconds = StunMetrics.Metrics.Meter.GetCurrentNanoSeconds()
		this._StartTime = currentNanoSeconds

		.Reset()
		StunMetrics.Collections.ListPool`2<StunMetrics.Metrics.Meter/SetItem/Definition,StunMetrics.Metrics.Meter/SetItem> MeterSetItemPool = dataPool.<MeterSetItemPool>k__BackingField
		StunMetrics.Collections.RefActionDelegate`1<StunMetrics.Metrics.Meter/SetItem> reset = StunMetrics.Metrics.Meter/SetItem/RefDelegates.Reset

		MeterSetItemPool.ForEach()
		return
		throw new System.NullReferenceException()


