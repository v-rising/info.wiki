Type: Metric


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.Core.MetricRegistry get_Registry()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.MetricContext get_BaseContext()
		  = .
		  = .
		  = .

		if (constant10 != 0)
		      = .
		      = .
		else
		endif
        
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local2
		return il2cppMethodInfo
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.Reporting.ReportingAPI get_Reports()
		  = .
		  = .
		return constant10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static System.Void .cctor()
		System.Int32 6 = 6
		System.Int32 100 = 100

		System.Int64 int64 = StunMetrics.Utils.TimeUnitExtensions.Convert()
		StunMetrics.Utils.Clock default = StunMetrics.Utils.Clock.Default

		System.Int64 seconds = default.Seconds
		StunMetrics.Utils.Clock systemDateTime = StunMetrics.Utils.Clock.SystemDateTime

		System.Int64 seconds2 = systemDateTime.Seconds
		System.TimeSpan maxValue = System.TimeSpan.MaxValue
		System.Int32 96 = 96
		ulong local10 = 0

		StunMetrics.Metric.SetRegistry()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static System.Void SetRegistry(StunMetrics.MetricConfig config)
		  = .

		.Destroy()
		StunMetrics.Core.MetricRegistry metricRegistry = new StunMetrics.Core.MetricRegistry()
		System.Int32 contextCapacity = config.ContextCapacity
		System.TimeSpan snapshotInterval = config.SnapshotInterval
		System.Int32 counterCapacity = config.CounterCapacity
		System.Int32 histogramCapacity_Uniform = config.HistogramCapacity_Uniform
		System.Int32 timerCapacity_Exponential = config.TimerCapacity_Exponential

		metricRegistry..ctor()
		. = metricRegistry
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static System.Void Initialize(StunMetrics.MetricConfig config)
		System.Int32 contextCapacity = config.ContextCapacity
		System.TimeSpan snapshotInterval = config.SnapshotInterval
		System.Int32 counterCapacity = config.CounterCapacity
		System.Int32 histogramCapacity_Uniform = config.HistogramCapacity_Uniform
		System.Int32 timerCapacity_Exponential = config.TimerCapacity_Exponential

		StunMetrics.Metric.SetRegistry()
		return
		System.Exception exception = new System.Exception()

		exception..ctor("Initialize MetricsLogger before Initializing Metric class") //(String message)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static System.String UnhashName(System.Int32 identifier)
		  = .

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    return local1
		endif
        
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError

		logError.Invoke("Tried to unhash an metric identifier that wasn't registered as a name.") //(T obj)
		System.String empty = System.String.Empty
		return empty
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.GaugeAPI Gauge(System.String name, StunMetrics.Unit unit, StunMetrics.MetricTags tags)

		StunMetrics.MetricContext baseContext = StunMetrics.Metric.BaseContext

		StunMetrics.GaugeAPI gaugeAPI = StunMetrics.Metric.Gauge()
		  = gaugeAPI.
		name. = gaugeAPI
		return name



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.GaugeAPI Gauge(StunMetrics.ContextId context, System.String name, StunMetrics.Unit unit, StunMetrics.MetricTags tags)
		ulong local4 = 0
		  = .

		if ( != 0)

		    if (name.m_stringLength == 0)
		          = .

		        System.Int32 int32 = .HashName()
		        ulong local7 = 0
		          = name.

		        ..ctor()
		          = .
		          = tags.
		          = tags.

		        StunMetrics.ContextId contextId = .ContextId
		        System.Int32 m_stringLength = name.m_stringLength

		        if (m_stringLength != 0)
		              = contextId.
		              = m_stringLength.

		            System.Boolean isValid = .IsValid()

		            if (isValid != False)
		                  = tags.
		                  = isValid.

		                StunMetrics.DataId orAdd = .GetOrAdd()
		            else
		                ulong local16 = 0
		            endif
                    
		            context. = local16
		            return context
		        endif
                
		        ulong local17 = 0
		        context. = local17
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.TimerAPI Timer(System.String name, StunMetrics.Unit unit, StunMetrics.TimeUnit rateUnit, StunMetrics.TimeUnit durationUnit, StunMetrics.SamplingType samplingType, System.Boolean reverseValuePriority, StunMetrics.MetricTags tags)
		System.Int32 local7 = durationUnit.value__

		StunMetrics.MetricContext baseContext = StunMetrics.Metric.BaseContext

		StunMetrics.TimerAPI timerAPI = StunMetrics.Metric.Timer()
		  = timerAPI.
		name. = timerAPI
		return name



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.TimerAPI Timer(StunMetrics.ContextId context, System.String name, StunMetrics.Unit unit, StunMetrics.TimeUnit rateUnit, StunMetrics.TimeUnit durationUnit, StunMetrics.SamplingType samplingType, System.Boolean reverseValuePriority, StunMetrics.MetricTags tags)
		ulong local8 = 0
		  = .

		if ( != 0)

		    if (name.m_stringLength == 0)
		          = .

		        System.Int32 int32 = .HashName()
		        ulong local11 = 0
		          = name.

		        ..ctor()
		          = .
		          = rateUnit.
		          = rateUnit.

		        StunMetrics.ContextId contextId = .ContextId
		        System.Int32 m_stringLength = name.m_stringLength

		        if (m_stringLength != 0)
		              = contextId.
		              = m_stringLength.

		            System.Boolean isValid = .IsValid()

		            if (isValid != False)
		                  = rateUnit.
		                  = isValid.

		                StunMetrics.DataId orAdd = .GetOrAdd()
		            else
		                ulong local20 = 0
		            endif
                    
		            context. = local20
		            return context
		        endif
                
		        ulong local21 = 0
		        context. = local21
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.HistogramAPI Histogram(System.String name, StunMetrics.Unit unit, StunMetrics.SamplingType samplingType, System.Boolean reverseValuePriority, StunMetrics.MetricTags tags)

		StunMetrics.MetricContext baseContext = StunMetrics.Metric.BaseContext

		StunMetrics.HistogramAPI histogramAPI = StunMetrics.Metric.Histogram()
		  = histogramAPI.
		name. = histogramAPI
		return name



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metric
	static StunMetrics.HistogramAPI Histogram(StunMetrics.ContextId context, System.String name, StunMetrics.Unit unit, StunMetrics.SamplingType samplingType, System.Boolean reverseValuePriority, StunMetrics.MetricTags tags)
		ulong local6 = 0
		  = .

		if ( != 0)

		    if (name.m_stringLength == 0)
		          = .

		        System.Int32 int32 = .HashName()
		        ulong local9 = 0
		          = name.

		        ..ctor()
		          = .
		          = samplingType.
		          = samplingType.

		        StunMetrics.ContextId contextId = .ContextId
		        System.Int32 m_stringLength = name.m_stringLength

		        if (m_stringLength != 0)
		              = contextId.
		              = m_stringLength.

		            System.Boolean isValid = .IsValid()

		            if (isValid != False)
		                  = samplingType.
		                  = isValid.

		                StunMetrics.DataId orAdd = .GetOrAdd()
		            else
		                ulong local18 = 0
		            endif
                    
		            context. = local18
		            return context
		        endif
                
		        ulong local19 = 0
		        context. = local19
		        throw new System.NullReferenceException()


