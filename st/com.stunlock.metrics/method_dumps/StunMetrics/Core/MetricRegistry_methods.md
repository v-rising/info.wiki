Type: MetricRegistry


	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.MetricRegistry
	System.Boolean get_Enabled()

		if (this.Config == 0)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean local2 = this._Destroyed == False
		return local2



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.MetricRegistry
	StunMetrics.MetricContext get_BaseContext()

		if ( != 0)
		    this. = 
		    this._Destroyed = 
		    return this
		endif
        
		this. = 0
		this._Destroyed = 0
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.MetricRegistry
	System.Void .ctor(StunMetrics.MetricConfig config)

		base..ctor()
		this._Destroyed = False
		System.Int32 contextCapacity = config.ContextCapacity
		this.Config = constant12
		System.TimeSpan snapshotInterval = config.SnapshotInterval
		this.Config.ContextCapacity = contextCapacity
		System.Int32 counterCapacity = config.CounterCapacity
		this.Config.SnapshotInterval = snapshotInterval
		System.Int32 histogramCapacity_Uniform = config.HistogramCapacity_Uniform
		this.Config.CounterCapacity = counterCapacity
		System.Int32 timerCapacity_Exponential = config.TimerCapacity_Exponential
		this.Config.HistogramCapacity_Uniform = histogramCapacity_Uniform
		this.Config.TimerCapacity_Exponential = timerCapacity_Exponential
		System.Int32 contextCapacity2 = config.ContextCapacity
		System.TimeSpan snapshotInterval2 = config.SnapshotInterval
		System.Int32 counterCapacity2 = config.CounterCapacity
		System.Int32 histogramCapacity_Uniform2 = config.HistogramCapacity_Uniform
		System.Int32 timerCapacity_Exponential2 = config.TimerCapacity_Exponential

		if (constant13 != 0)
		    StunMetrics.Core.MetricPool metricPool = new StunMetrics.Core.MetricPool()
		    System.Int32 contextCapacity3 = config.ContextCapacity
		    System.TimeSpan snapshotInterval3 = config.SnapshotInterval
		    System.Int32 counterCapacity3 = config.CounterCapacity
		    System.Int32 histogramCapacity_Uniform3 = config.HistogramCapacity_Uniform
		    System.Int32 timerCapacity_Exponential3 = config.TimerCapacity_Exponential

		    metricPool..ctor()
		    this.DataPool = metricPool
		    StunMetrics.Core.MetricPool dataPool = this.DataPool
		else
		    ulong local24 = 0
		    this.DataPool = local24
		endif
        
		StunMetrics.Metrics.Contexts contexts = new StunMetrics.Metrics.Contexts()

		contexts..ctor(local24) //(ContextPool contextPool)
		this.Contexts = contexts
		StunMetrics.Metrics.Histograms histograms = new StunMetrics.Metrics.Histograms()

		histograms..ctor()
		histograms._Registry = this
		this.Histograms = histograms
		StunMetrics.Metrics.Gauges gauges = new StunMetrics.Metrics.Gauges()

		gauges..ctor()
		gauges._Registry = this
		this.Gauges = gauges
		StunMetrics.Metrics.Meters meters = new StunMetrics.Metrics.Meters()

		meters..ctor()
		meters._Registry = this
		this.Meters = meters
		StunMetrics.Metrics.Counters counters = new StunMetrics.Metrics.Counters()

		counters..ctor()
		counters._Registry = this
		this.Counters = counters
		StunMetrics.Metrics.Timers timers = new StunMetrics.Metrics.Timers()

		timers..ctor()
		timers._Registry = this
		StunMetrics.Metrics.Timers/DisposeTimerDelegate disposeTimerDelegate = new StunMetrics.Metrics.Timers/DisposeTimerDelegate()
		disposeTimerDelegate.method_ptr = TimerContextDisposed
		disposeTimerDelegate.method = TimerContextDisposed
		disposeTimerDelegate.m_target = timers
		timers._TimerContextDisposed = disposeTimerDelegate
		this.Timers = timers
		StunMetrics.Reporting.ReportingAPI reportingAPI = new StunMetrics.Reporting.ReportingAPI()

		reportingAPI..ctor()
		reportingAPI._Registry = this
		this.Reports = reportingAPI
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Core.MetricRegistry
	System.Void Destroy()
		StunMetrics.Core.MetricPool dataPool = this.DataPool

		if (dataPool != 0)
		    StunMetrics.Core.TimerQueue`1<StunMetrics.DataId> TimerQueue = dataPool.<TimerQueue>k__BackingField

		    TimerQueue.Destroy()
		endif
        
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		if (constant10 == 0)
            goto INSN_18259791B
        endif

		INSN_18259791B:
		ulong local5 = 0

		System.String string = System.String.Concat("Exception while destroying metrics registry. ", local5) //(String str0, String str1)

		logError.Invoke(string) //(T obj)
		. = 1
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()


