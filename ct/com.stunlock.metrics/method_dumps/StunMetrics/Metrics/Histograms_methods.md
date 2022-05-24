Type: Histograms


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histograms
	System.Void .ctor(StunMetrics.Core.MetricRegistry registry)

		base..ctor()
		this._Registry = registry



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histograms
	System.Void Update(StunMetrics.DataId histogramId, System.Int64 value)
		StunMetrics.Core.MetricRegistry _Registry = this._Registry

		if (_Registry.Config != 0)

		    if (_Registry._Destroyed == False)
		        StunMetrics.Core.MetricPool dataPool = _Registry.DataPool
		        StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot> Histograms = dataPool.<Histograms>k__BackingField
		        StunMetrics.Core.MetricRegistry _Registry2 = this._Registry
		        StunMetrics.Core.MetricPool dataPool2 = _Registry2.DataPool
		        System.Byte generation = histogramId.Generation
		          = .

		        Histograms.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histograms
	StunMetrics.DataId GetOrAdd(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition> metricId)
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


