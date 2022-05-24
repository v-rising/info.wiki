Type: Gauges


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Gauges
	System.Void .ctor(StunMetrics.Core.MetricRegistry registry)

		base..ctor()
		this._Registry = registry



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Gauges
	System.Void SetValue(StunMetrics.DataId gaugeId, System.Double value)
		StunMetrics.Core.MetricRegistry _Registry = this._Registry

		if (_Registry.Config != 0)

		    if (_Registry._Destroyed == False)
		        StunMetrics.Core.MetricPool dataPool = _Registry.DataPool
		        StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Gauge,StunMetrics.Metrics.GaugeDefinition,StunMetrics.Reporting.GaugeSnapshot,StunMetrics.Reporting.GaugeSnapshot> Gauges = dataPool.<Gauges>k__BackingField
		        System.Byte generation = gaugeId.Generation
		          = .

		        Gauges.Do<System.Double>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Gauges
	StunMetrics.DataId GetOrAdd(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition> metricId)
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
                    
		            ulong local7 = 0
		            throw new System.NullReferenceException()


