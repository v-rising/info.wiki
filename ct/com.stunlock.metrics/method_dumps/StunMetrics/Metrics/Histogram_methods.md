Type: Histogram


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram
	StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition> get_MetricId()
		this._ReservoirId = 
		this.<MetricId>k__BackingField = 



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram
	System.Void set_MetricId(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition> value)
		  = value.
		this.<MetricId>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram
	System.Void Initialize(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition> metricId, StunMetrics.DataId metricDataId, StunMetrics.Core.MetricPool dataPool)
		  = metricId.
		this.<MetricId>k__BackingField = constant1



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram
	StunMetrics.Reporting.UnprocessedHistogramSnapshot CreateSnapshot(StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		StunMetrics.MetricConfig local3 = dataPool.Config
		  = snapshot.
		System.Int32 local4 = dataPool.Config.ContextCapacity
		System.TimeSpan local5 = dataPool.Config.SnapshotInterval
		. = 0

		StunMetrics.Reporting.UnprocessedHistogramSnapshot local6 = this.GetSnapshot()
		StunMetrics.Metrics.Reservoirs.ReservoirType local7 = local6._ReservoirType
		this._ReservoirId = constant4
		StunMetrics.Metrics.Histogram/UserValueData local8 = local6._LastUserValue
		this.<MetricId>k__BackingField = local7



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram
	System.Void Dispose(StunMetrics.Core.MetricPool dataPool)
		StunMetrics.Metrics.Reservoirs.ReservoirPool Reservoirs = dataPool.<Reservoirs>k__BackingField

		Reservoirs.DisposeAndReturn()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram
	System.Void Reset(StunMetrics.Core.MetricPool dataPool)
		StunMetrics.Metrics.Reservoirs.ReservoirPool Reservoirs = dataPool.<Reservoirs>k__BackingField

		if (Do != 0)

		    if (Do != 0)

		        if (Do == 1)
		            StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool = Reservoirs._SlidingWindowReservoirPool
		            StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> reset = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Reset

		            _SlidingWindowReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		        endif
                
		        return
		    endif
            
		    StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> _UniformReservoirPool = Reservoirs._UniformReservoirPool
		    StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructUniformReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> reset2 = StunMetrics.Metrics.Reservoirs.StructUniformReservoir/RefDelegates.Reset

		    _UniformReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		    return
		endif
        
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = Reservoirs._ExponentialReservoirPool
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> reset3 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.Reset

		_ExponentialReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram
	System.Void Update(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirs, System.Int64 value)

		if (Do != 0)

		    if (Do != 0)

		        if (Do == 1)
		            StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool = reservoirs._SlidingWindowReservoirPool
		            StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> update = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Update

		            _SlidingWindowReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		        endif
                
		        return
		    endif
            
		    StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> _UniformReservoirPool = reservoirs._UniformReservoirPool
		    StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.StructUniformReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> update2 = StunMetrics.Metrics.Reservoirs.StructUniformReservoir/RefDelegates.Update

		    _UniformReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		endif
        
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = reservoirs._ExponentialReservoirPool
		StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> update3 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.Update

		_ExponentialReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		throw new System.NullReferenceException()


