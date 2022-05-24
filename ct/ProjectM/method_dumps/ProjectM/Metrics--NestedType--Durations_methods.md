Type: Durations


	Generated Pseudocode:

	Declaring Type: ProjectM.Metrics/Durations
	static System.Void Initialize()
		ulong local0 = 0
		StunMetrics.Unit none = StunMetrics.Unit.None

		StunMetrics.GaugeAPI gaugeAPI = StunMetrics.Metric.Gauge()
		  = gaugeAPI.
		. = gaugeAPI
		StunMetrics.Unit milliSeconds = StunMetrics.Unit.MilliSeconds

		StunMetrics.GaugeAPI gaugeAPI2 = StunMetrics.Metric.Gauge()
		  = gaugeAPI2.
		. = gaugeAPI2
		StunMetrics.Unit none2 = StunMetrics.Unit.None

		StunMetrics.HistogramAPI histogramAPI = StunMetrics.Metric.Histogram()
		  = histogramAPI.
		. = histogramAPI
		StunMetrics.Unit milliSeconds2 = StunMetrics.Unit.MilliSeconds

		StunMetrics.TimerAPI timerAPI = StunMetrics.Metric.Timer()
		  = timerAPI.
		. = timerAPI

		StunMetrics.Unit unit = StunMetrics.Unit.Custom("Days") //(String name)

		StunMetrics.GaugeAPI gaugeAPI3 = StunMetrics.Metric.Gauge()
		  = gaugeAPI3.
		. = gaugeAPI3
		StunMetrics.Unit frames = StunMetrics.Unit.Frames

		StunMetrics.GaugeAPI gaugeAPI4 = StunMetrics.Metric.Gauge()
		  = gaugeAPI4.
		. = gaugeAPI4
		StunMetrics.Unit seconds = StunMetrics.Unit.Seconds

		StunMetrics.GaugeAPI gaugeAPI5 = StunMetrics.Metric.Gauge()
		  = gaugeAPI5.
		. = gaugeAPI5
		StunMetrics.Unit seconds2 = StunMetrics.Unit.Seconds

		StunMetrics.GaugeAPI gaugeAPI6 = StunMetrics.Metric.Gauge()
		  = gaugeAPI6.
		. = gaugeAPI6
		return


