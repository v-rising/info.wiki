Type: Timers


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers
	System.Void .ctor(StunMetrics.Core.MetricRegistry registry)

		base..ctor()
		this._Registry = registry
		StunMetrics.Metrics.Timers/DisposeTimerDelegate disposeTimerDelegate = new StunMetrics.Metrics.Timers/DisposeTimerDelegate()
		disposeTimerDelegate.method_ptr = TimerContextDisposed
		disposeTimerDelegate.method = TimerContextDisposed
		disposeTimerDelegate.m_target = this
		this._TimerContextDisposed = disposeTimerDelegate



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers
	StunMetrics.DataId GetOrAdd(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition> metricId)
		  = metricId.

		if ( != 0)

		    if ( == 0)

		        StunMetrics.ContextId contextId = .ContextId

		        if ( != 0)
		              = contextId.

		            System.Boolean isValid = .IsValid()

		            if (isValid != False)
		                  = metricId.
		                  = isValid.

		                StunMetrics.DataId orAdd = .GetOrAdd()
		                System.Byte generation = orAdd.Generation
		                this. = generation
		                return this
		            endif
                    
		            ulong local8 = 0
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers
	System.Void TimerContextDisposed(StunMetrics.DataId timerId, System.Int64 duration, StunMetrics.TimeUnit unit)
		System.Int32 local4 = unit.value__
		StunMetrics.Core.MetricRegistry _Registry = this._Registry

		if (_Registry.Config != 0)

		    if (_Registry._Destroyed == False)
		        StunMetrics.Core.MetricPool dataPool = _Registry.DataPool
		        StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer,StunMetrics.Metrics.TimerDefinition,StunMetrics.Reporting.UnprocessedTimerSnapshot,StunMetrics.Reporting.TimerSnapshot> Timers = dataPool.<Timers>k__BackingField
		        StunMetrics.Collections.ReferencePool`1<T> Pool = Timers.<Pool>k__BackingField
		        StunMetrics.Core.MetricRegistry _Registry2 = this._Registry
		        System.Byte generation = timerId.Generation
		        StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Timer,StunMetrics.Core.MetricPool,System.Int64,StunMetrics.TimeUnit> contextDisposed = StunMetrics.Metrics.Timer/RefDelegates.ContextDisposed

		        Pool.Do<StunMetrics.Core.MetricPool, System.Int64, StunMetrics.TimeUnit>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timers
	System.Void Record(StunMetrics.DataId timerId, System.Int64 duration, StunMetrics.TimeUnit unit)
		System.Int32 local4 = unit.value__
		StunMetrics.Core.MetricRegistry _Registry = this._Registry

		if (_Registry.Config != 0)

		    if (_Registry._Destroyed == False)
		        StunMetrics.Core.MetricPool dataPool = _Registry.DataPool
		        StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Timer,StunMetrics.Metrics.TimerDefinition,StunMetrics.Reporting.UnprocessedTimerSnapshot,StunMetrics.Reporting.TimerSnapshot> Timers = dataPool.<Timers>k__BackingField
		        StunMetrics.Core.MetricRegistry _Registry2 = this._Registry
		        System.Byte generation = timerId.Generation
		        StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Timer,StunMetrics.Core.MetricPool,System.Int64,StunMetrics.TimeUnit> record = StunMetrics.Metrics.Timer/RefDelegates.Record

		        Timers.Do<StunMetrics.Core.MetricPool, System.Int64, StunMetrics.TimeUnit>()
		    endif
            
		    return
		    throw new System.NullReferenceException()


