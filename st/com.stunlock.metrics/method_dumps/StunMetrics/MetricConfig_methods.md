Type: MetricConfig


	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricConfig
	System.Int32 get_TotalMetricCount()
		System.Int32 timerCapacity_SlidingWindow = this.TimerCapacity_SlidingWindow
		return timerCapacity_SlidingWindow



	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricConfig
	System.Int32 get_TotalTimerCapacity()
		System.Int32 timerCapacity_SlidingWindow = this.TimerCapacity_SlidingWindow
		return timerCapacity_SlidingWindow



	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricConfig
	System.Int32 get_TotalHistogramCapacity()
		System.Int32 histogramCapacity_SlidingWindow = this.HistogramCapacity_SlidingWindow
		return histogramCapacity_SlidingWindow



	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricConfig
	System.Void .ctor(System.Boolean enabled, System.String baseContextName, System.Int32 snapshotCapacity, System.Int32 snapshotListenerCapacity, System.TimeSpan snapshotInterval, System.Int32 contextCapacity, System.Int32 gaugeCapacity, System.Int32 performanceCounterCapacity, System.Int32 counterCapacity, System.Int32 counterSetItemCapacity, System.Int32 meterCapacity, System.Int32 meterSetItemCapacity, System.Int32 histogramCapacity_Uniform, System.Int32 histogramCapacity_Exponential, System.Int32 histogramCapacity_SlidingWindow, System.Int32 timerCapacity_Uniform, System.Int32 timerCapacity_Exponential, System.Int32 timerCapacity_SlidingWindow, System.UInt32 individualReservoirSize)
		this.Enabled = enabled
		this.BaseContextName = baseContextName
		this.SnapshotListenerCapacity = 0
		this.SnapshotInterval = 0
		this.ContextCapacity = 0
		this.GaugeCapacity = 0
		this.PerformanceCounterCapacity = 0
		this.CounterCapacity = 0
		this.CounterSetItemCapacity = 0
		this.MeterCapacity = 0
		this.MeterSetItemCapacity = 0
		this.HistogramCapacity_Uniform = 0
		this.HistogramCapacity_Exponential = 0
		this.HistogramCapacity_SlidingWindow = 0
		this.TimerCapacity_Uniform = 0
		this.TimerCapacity_Exponential = 0
		this.TimerCapacity_SlidingWindow = 0
		this.SnapshotCapacity = snapshotCapacity
		this.IndividualReservoirSize = 0
		return


