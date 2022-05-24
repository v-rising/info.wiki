Type: UnprocessedHistogramSnapshot


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
	System.Void .ctor(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, StunMetrics.Metrics.Reservoirs.ReservoirType reservoirType, StunMetrics.DataId unprocessedArrayId, StunMetrics.Metrics.Histogram/UserValueData lastUserValue, System.Int64 totalSampleCount, System.Boolean reverseValuePriority)
		System.Int32 local7 = reservoirType.value__
		this._ReservoirPool = reservoirPool
		System.Byte generation = unprocessedArrayId.Generation
		this._UnprocessedArrayId.Generation = generation
		this._LastUserValue = 0
		this._TotalSampleCount = 0
		this._ReservoirType = local7
		this._ReverseValuePriority = 0
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
	System.Void PostLockProcessAndAddToSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition> metricKey, StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		ulong local4 = 0

		StunMetrics.Reporting.HistogramSnapshot local5 = this.GetProcessedSnapshot()
		System.Double local6 = local5.Max
		System.Double local7 = local5.Mean
		System.Boolean local8 = local5.Median.has_value
		System.Boolean local9 = local5.Percentile75.has_value
		System.Boolean local10 = local5.Percentile95.has_value
		System.Boolean local11 = local5.Percentile98.has_value
		System.Boolean local12 = local5.Percentile99.has_value
		System.Boolean local13 = local5.Percentile999.has_value
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.Reporting.HistogramSnapshot> local15 = snapshot.Histograms
		  = metricKey.



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.UnprocessedHistogramSnapshot
	StunMetrics.Reporting.HistogramSnapshot GetProcessedSnapshot()

		if ("{il2cpp array field il2cppMethodInfo->}" != 0)

		    if (ExponentiallyDecayingReservoir != 0)

		        if (ExponentiallyDecayingReservoir == 2)

		            StunMetrics.Reporting.HistogramSnapshot histogramSnapshot = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir.ProcessSnapshot()
		            System.Double double = histogramSnapshot.Max
		            this._IsValid = constant11
		            System.Double mean = histogramSnapshot.Mean
		            this._ReservoirType = double
		            System.Boolean has_value = histogramSnapshot.Median.has_value
		            this._LastUserValue = mean
		            System.Boolean has_value2 = histogramSnapshot.Percentile75.has_value
		            this._ReverseValuePriority = has_value
		            System.Boolean has_value3 = histogramSnapshot.Percentile95.has_value
		            this. = has_value2
		            System.Boolean has_value4 = histogramSnapshot.Percentile98.has_value
		            this. = has_value3
		            System.Boolean has_value5 = histogramSnapshot.Percentile99.has_value
		            this. = has_value4
		            System.Boolean has_value6 = histogramSnapshot.Percentile999.has_value
		            this. = has_value5
		            this. = has_value6
		            return this
		        endif
                

		        StunMetrics.Reporting.HistogramSnapshot histogramSnapshot2 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.ProcessSnapshot()
		        System.Double double2 = histogramSnapshot2.Max
		        this._IsValid = constant22
		        System.Double mean2 = histogramSnapshot2.Mean
		        this._ReservoirType = double2
		        System.Boolean has_value7 = histogramSnapshot2.Median.has_value
		        this._LastUserValue = mean2
		        System.Boolean has_value8 = histogramSnapshot2.Percentile75.has_value
		        this._ReverseValuePriority = has_value7
		        System.Boolean has_value9 = histogramSnapshot2.Percentile95.has_value
		        this. = has_value8
		        System.Boolean has_value10 = histogramSnapshot2.Percentile98.has_value
		        this. = has_value9
		        System.Boolean has_value11 = histogramSnapshot2.Percentile99.has_value
		        this. = has_value10
		        System.Boolean has_value12 = histogramSnapshot2.Percentile999.has_value
		        this. = has_value11
		        this. = has_value12
		        return this
		    endif
            
		    this._IsValid = 0
		    this._ReservoirType = 0
		    this._LastUserValue = 0
		    this._ReverseValuePriority = 0
		    this. = 0
		    this. = 0
		    this. = 0
		    this. = 0
		    this. = 0
		    return this
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor()


