Type: ReportingPool


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool
	System.Void .ctor(StunMetrics.Core.MetricPool dataPool, StunMetrics.MetricConfig config)

		base..ctor()
		this._DataPool = dataPool
		System.Int32 contextCapacity = config.ContextCapacity
		ulong local6 = 0

		..ctor()
		ulong local9 = 0
		this._ListenerIds = 
		this._ListenerIds = 
		this._ListenerIds = 
		System.Collections.Generic.Dictionary`2<StunMetrics.DataId,StunMetrics.Reporting.ReportSnapshotDelegate> dictionary = new System.Collections.Generic.Dictionary`2<StunMetrics.DataId,StunMetrics.Reporting.ReportSnapshotDelegate>()

		dictionary..ctor(local9) //(Int32 capacity)
		this._Listeners = dictionary
		local10 = local12
		System.Collections.Generic.List`1<StunMetrics.Reporting.ReportingPool/ActiveListener> list = new System.Collections.Generic.List`1<StunMetrics.Reporting.ReportingPool/ActiveListener>()

		list..ctor()
		this._ActiveListeners = list
		System.Int32 contextCapacity2 = config.ContextCapacity
		ulong local16 = 0
		System.Int64 local17 = 1

		..ctor(contextCapacity2, local17, local16) //(Int32 capacity, Boolean resizable, Int32 minFreeIndices)
		this._SnapshotIds = 
		this._SnapshotIds = 
		this._SnapshotIds = 
		System.Int32 contextCapacity3 = config.ContextCapacity
		StunMetrics.Reporting.MetricSnapshot[] local20 = new StunMetrics.Reporting.MetricSnapshot[contextCapacity3]
		this._Snapshots = local20
		StunMetrics.Reporting.MetricSnapshot[] _Snapshots = this._Snapshots

		while (local6 < _Snapshots.Length)
		    StunMetrics.Reporting.MetricSnapshot metricSnapshot = new StunMetrics.Reporting.MetricSnapshot()

		    metricSnapshot..ctor()

		    if (metricSnapshot != 0)

		        if (metricSnapshot == 0)
                    goto INSN_18259D8C8
                endif
		    endif
            
		    local6 += 4
		    metricSnapshot. = metricSnapshot
		    StunMetrics.Reporting.MetricSnapshot[] _Snapshots2 = this._Snapshots
		    local6 += 1
		endwhile
        
		StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId> tickDelegate = new StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId>()

		tickDelegate..ctor(this, {'SnapshotTick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this._SnapshotTick = tickDelegate

		System.Double totalMilliseconds = .TotalMilliseconds

		if (_Snapshots2 == 0)
            goto INSN_18259D86F
        endif
		StunMetrics.Core.MetricPool _DataPool = this._DataPool
		StunMetrics.Core.TimerQueue`1<StunMetrics.DataId> TimerQueue = _DataPool.<TimerQueue>k__BackingField
		ulong local36 = 0

		System.Double totalMilliseconds2 = .TotalMilliseconds

		System.Double totalMilliseconds3 = .TotalMilliseconds
		StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId> _SnapshotTick = this._SnapshotTick

		StunMetrics.DataId dataId = .Enqueue(TimerQueue, contextCapacity, totalMilliseconds2, local6) //(T tagData, Double intervalMS, Double dueTime, TickDelegate tick)

		INSN_18259D86F:
		return
		throw new System.NullReferenceException()

		INSN_18259D8C8:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool
	StunMetrics.DataId AddSnapshotListener(StunMetrics.Reporting.ReportSnapshotDelegate report)
		ulong local2 = 0

		System.Boolean boolean = .Get()

		if (boolean != False)
		    System.DelegateData data = report.data

		    data.set_Item()
		endif
        
		this. = local2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool
	System.Void SnapshotTick(StunMetrics.DataId timerId, StunMetrics.DataId reporterId)

		this.ProduceSnapshot()
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool
	System.Void ProduceSnapshot()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean snapshot = this.GetSnapshot(local1) //(MetricSnapshot& snapshot)

		if (snapshot != False)

		    .Enter(local1) //(Boolean& taken)
		    System.Collections.Generic.Dictionary`2<StunMetrics.DataId,StunMetrics.Reporting.ReportSnapshotDelegate> _Listeners = this._Listeners

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		    System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        System.Collections.Generic.List`1<StunMetrics.Reporting.ReportingPool/ActiveListener> _ActiveListeners = this._ActiveListeners
		          = local1.

		        _ActiveListeners.Add()
		    endif
            
		    local1 += 1

		    .Dispose()

		    if (constant27 != 0)
                goto INSN_18259D2B8
            endif

		    if (local1 == 0)
                goto INSN_18259D19C
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 117)
                goto INSN_18259D19C
            endif

		    INSN_18259D19C:

		    if ( == 0)
                goto INSN_18259D1C3
            endif

		    INSN_18259D1C3:

		    if (constant35 != 0)
                goto INSN_18259D2C8
            endif

		    if (local1 == 0)
                goto INSN_18259D1DE
            endif
		    System.Int32 -1 = 4294967295

		    INSN_18259D1DE:

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current2 = enumerator2.current
		    System.Int32 getEnumeratorRetType2 = enumerator2.getEnumeratorRetType

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_18259D26D
            endif

		    getEnumeratorRetType2.Invoke()

		    INSN_18259D26D:

		    .Dispose()

		    if (constant50 != 0)
                goto INSN_18259D2D9
            endif
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18259D2B8:
		throw new System.NullReferenceException()

		INSN_18259D2C8:
		throw new System.NullReferenceException()

		INSN_18259D2D9:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool
	System.Void ReturnSnapshot(StunMetrics.DataId listenerId, StunMetrics.DataId snapshotId)
		. = 18446744073709551614
		ulong local3 = 0

		.Enter(local3) //(Boolean& taken)
		System.Collections.Generic.List`1<StunMetrics.Reporting.ReportingPool/ActiveListener> _ActiveListeners = this._ActiveListeners
		System.Byte generation = listenerId.Generation
		System.Byte generation2 = snapshotId.Generation

		System.Boolean boolean = _ActiveListeners.Remove()
		System.Byte generation3 = snapshotId.Generation

		System.Boolean boolean2 = this.HasRemainingListeners()

		if (boolean2 == False)
		    System.Byte generation4 = snapshotId.Generation

		    System.Boolean boolean3 = .Return()
		endif
        

		if ( == 0)
            goto INSN_18259D416
        endif
		. = 0

		INSN_18259D416:

		if (local8 != 0)
            goto INSN_18259D43B
        endif
		return
		throw new System.NullReferenceException()

		INSN_18259D43B:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool
	System.Boolean HasRemainingListeners(StunMetrics.DataId snapshotId)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<StunMetrics.Reporting.ReportingPool/ActiveListener> _ActiveListeners = this._ActiveListeners

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (constant15 == constant14)
		        System.Byte generation = snapshotId.Generation

		        if ( == constant16)
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (constant18 != 0)
                    goto INSN_18259CF7D
                endif

		        if (local5 == 0)
                    goto INSN_18259CF73
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 70)
                    goto INSN_18259CF73
                endif
		        return local4

		        INSN_18259CF73:
		        throw new System.NullReferenceException()

		        INSN_18259CF7D:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportingPool
	System.Boolean GetSnapshot(StunMetrics.Reporting.MetricSnapshot& snapshot)

		if (constant1 == 0)
		endif
        
		ulong local4 = 0

		System.Boolean boolean = .Get()

		if (boolean == False)
            goto INSN_18259CCD6
        endif
		StunMetrics.Reporting.MetricSnapshot[] _Snapshots = this._Snapshots
		StunMetrics.Reporting.MetricSnapshot metricSnapshot = _Snapshots[boolean]
		snapshot. = metricSnapshot
		StunMetrics.Core.MetricPool _DataPool = this._DataPool
		StunMetrics.Metrics.ContextPool contextPool = _DataPool.ContextPool
		System.Threading.ReaderWriterLockSlim snapshotContextLock = contextPool.SnapshotContextLock

		if (snapshotContextLock == 0)
            goto INSN_18259C9BB
        endif

		snapshotContextLock.EnterReadLock()

		INSN_18259C9BB:
		StunMetrics.Core.MetricPool _DataPool2 = this._DataPool
		StunMetrics.Metrics.ContextPool contextPool2 = _DataPool2.ContextPool
		  = contextPool2.
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		StunMetrics.Core.MetricPool _DataPool3 = this._DataPool
		StunMetrics.Metrics.ContextPool contextPool3 = _DataPool3.ContextPool

		contextPool3.FillSnapshot()
		StunMetrics.Core.MetricPool _DataPool4 = this._DataPool
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Gauge,StunMetrics.Metrics.GaugeDefinition,StunMetrics.Reporting.GaugeSnapshot,StunMetrics.Reporting.GaugeSnapshot> Gauges = _DataPool4.<Gauges>k__BackingField

		Gauges.FillSnapshot()
		StunMetrics.Core.MetricPool _DataPool5 = this._DataPool
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter,StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot,StunMetrics.Reporting.MeterSnapshot> Meters = _DataPool5.<Meters>k__BackingField

		Meters.FillSnapshot()
		StunMetrics.Core.MetricPool _DataPool6 = this._DataPool
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer,StunMetrics.Metrics.TimerDefinition,StunMetrics.Reporting.UnprocessedTimerSnapshot,StunMetrics.Reporting.TimerSnapshot> Timers = _DataPool6.<Timers>k__BackingField

		Timers.FillSnapshot()
		StunMetrics.Core.MetricPool _DataPool7 = this._DataPool
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Counter,StunMetrics.Metrics.CounterDefinition,StunMetrics.Reporting.CounterSnapshot,StunMetrics.Reporting.CounterSnapshot> Counters = _DataPool7.<Counters>k__BackingField

		Counters.FillSnapshot()
		StunMetrics.Core.MetricPool _DataPool8 = this._DataPool
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot> Histograms = _DataPool8.<Histograms>k__BackingField

		Histograms.FillSnapshot()

		if (snapshotContextLock == 0)
            goto INSN_18259CCB6
        endif

		snapshotContextLock.ExitReadLock()

		INSN_18259CCB6:

		if (constant79 != 0)
            goto INSN_18259CDA6
        endif
		return True

		INSN_18259CCD6:
		System.Action`1<System.String> logWarning = StunMetrics.MetricsLogger.LogWarning

		logWarning.Invoke("No buffered snapshot available. The allocated ones have not been returned. No snapshot will be generated.") //(T obj)
		snapshot. = 0
		throw new System.NullReferenceException()


