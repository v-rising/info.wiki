Type: ReservoirPool


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> get_WeightedSampleArrayPool()
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool = this._WeightedSampleArrayPool
		return _WeightedSampleArrayPool



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> get_UserValueArrayPool()
		StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool = this._UserValueArrayPool
		return _UserValueArrayPool



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	System.Void .ctor(StunMetrics.Core.MetricPool dataPool, StunMetrics.MetricConfig config)

		base..ctor()
		System.Int32 histogramCapacity_Uniform = config.HistogramCapacity_Uniform
		this._DataPool = dataPool
		histogramCapacity_Uniform += TickDelegate
		 += TickDelegate
		StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId> tickDelegate = new StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId>()

		tickDelegate..ctor(this, {'ExponentialRescaleTick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		this._ExponentialRescaleTick = tickDelegate
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> referencePool = new StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir>()

		referencePool..ctor()
		this._ExponentialReservoirPool = referencePool
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> referencePool2 = new StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir>()
		ulong local15 = 0
		ulong local17 = 0

		referencePool2..ctor(histogramCapacity_Uniform, local17, local15) //(Int32 capacity, Boolean resizeable, Boolean individualReferenceLocks)
		this._UniformReservoirPool = referencePool2
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> referencePool3 = new StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir>()

		referencePool3..ctor()
		this._SlidingWindowReservoirPool = referencePool3
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> sortedListPool = new StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample>()

		sortedListPool..ctor()
		this._WeightedSampleArrayPool = sortedListPool
		StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> arrayPool = new StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData>()
		System.Int32 local26 = histogramCapacity_Uniform + 1
		local26 += 

		arrayPool..ctor()
		this._UserValueArrayPool = arrayPool
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool = this._WeightedSampleArrayPool

		StunMetrics.DataId dataId = .NewArray()
		StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool = this._UserValueArrayPool
		System.Byte generation = dataId.Generation
		this._WeightedSampleArraySnapshotId.Generation = generation

		StunMetrics.DataId dataId2 = .NewArray()
		System.Byte generation2 = dataId2.Generation
		this._UserValueArraySnapshotId.Generation = generation2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	StunMetrics.Metrics.Reservoirs.ReservoirId New(StunMetrics.Metrics.Reservoirs.ReservoirType type)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo == 1)
		              = type.

		            StunMetrics.DataId dataId = .New()
		              = type.
		            StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> initialize = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Initialize

		            il2cppMethodInfo.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		        else
		              = type.

		            StunMetrics.DataId dataId2 = .New()
		              = type.
		            StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructUniformReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> initialize2 = StunMetrics.Metrics.Reservoirs.StructUniformReservoir/RefDelegates.Initialize

		            il2cppMethodInfo.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		        else
		              = type.

		            StunMetrics.DataId dataId3 = .New()
		              = type.
		            StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.DataId,StunMetrics.Metrics.Reservoirs.ReservoirPool> initialize3 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.Initialize

		            il2cppMethodInfo.Do<StunMetrics.DataId, StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		        endif
                
		        this. = 
		        return this
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	System.Void Reset(StunMetrics.Metrics.Reservoirs.ReservoirId id)

		if (Do != 0)

		    if (Do != 0)

		        if (Do == 1)
		            StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool = this._SlidingWindowReservoirPool
		            StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> reset = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Reset

		            _SlidingWindowReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		        endif
                
		        return
		    endif
            
		    StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> _UniformReservoirPool = this._UniformReservoirPool
		    StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructUniformReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> reset2 = StunMetrics.Metrics.Reservoirs.StructUniformReservoir/RefDelegates.Reset

		    _UniformReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		    return
		endif
        
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = this._ExponentialReservoirPool
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> reset3 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.Reset

		_ExponentialReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	System.Void DisposeAndReturn(StunMetrics.Metrics.Reservoirs.ReservoirId id)

		if (Return != 0)

		    if (Return != 0)

		        if (Return == 1)
		            StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool = this._SlidingWindowReservoirPool
		            StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> dispose = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Dispose

		            _SlidingWindowReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		            StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool2 = this._SlidingWindowReservoirPool

		            _SlidingWindowReservoirPool2.Return()
		        endif
                
		        return
		    endif
            
		    StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> _UniformReservoirPool = this._UniformReservoirPool
		    StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructUniformReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> dispose2 = StunMetrics.Metrics.Reservoirs.StructUniformReservoir/RefDelegates.Dispose

		    _UniformReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		    StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> _UniformReservoirPool2 = this._UniformReservoirPool

		    _UniformReservoirPool2.Return()
		    return
		endif
        
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = this._ExponentialReservoirPool
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> dispose3 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.Dispose

		_ExponentialReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool2 = this._ExponentialReservoirPool

		_ExponentialReservoirPool2.Return()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	System.Void Update(StunMetrics.Metrics.Reservoirs.ReservoirId reservoir, System.Int64 value)

		if (Do != 0)

		    if (Do != 0)

		        if (Do == 1)
		            StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool = this._SlidingWindowReservoirPool
		            StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> update = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Update

		            _SlidingWindowReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		        endif
                
		        return
		    endif
            
		    StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> _UniformReservoirPool = this._UniformReservoirPool
		    StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.StructUniformReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> update2 = StunMetrics.Metrics.Reservoirs.StructUniformReservoir/RefDelegates.Update

		    _UniformReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		endif
        
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = this._ExponentialReservoirPool
		StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> update3 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.Update

		_ExponentialReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	StunMetrics.Reporting.UnprocessedHistogramSnapshot GetSnapshot(StunMetrics.Metrics.Reservoirs.ReservoirId reservoir, System.Boolean reverseValuePriority)

		if (ResetArray != 0)

		    if (ResetArray != 0)

		        if (ResetArray == 1)
		              = reservoir.
		              = reservoir.

		            .ResetArray()
		              = reservoir.
		            StunMetrics.Collections.RefFuncDelegate`5<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,StunMetrics.DataId,System.Boolean,StunMetrics.Reporting.UnprocessedHistogramSnapshot> getSnapshot = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.GetSnapshot
		              = reservoir.

		            StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool = .Get<StunMetrics.Metrics.Reservoirs.ReservoirPool, StunMetrics.DataId, System.Boolean, StunMetrics.Reporting.UnprocessedHistogramSnapshot>()
		        else
		              = reservoir.
		              = reservoir.

		            .ResetArray()
		              = reservoir.
		            StunMetrics.Collections.RefFuncDelegate`5<StunMetrics.Metrics.Reservoirs.StructUniformReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,StunMetrics.DataId,System.Boolean,StunMetrics.Reporting.UnprocessedHistogramSnapshot> getSnapshot2 = StunMetrics.Metrics.Reservoirs.StructUniformReservoir/RefDelegates.GetSnapshot
		              = reservoir.

		            StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool2 = .Get<StunMetrics.Metrics.Reservoirs.ReservoirPool, StunMetrics.DataId, System.Boolean, StunMetrics.Reporting.UnprocessedHistogramSnapshot>()
		        else
		              = reservoir.
		              = reservoir.

		            .ResetArray()
		              = reservoir.
		            StunMetrics.Collections.RefFuncDelegate`5<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,StunMetrics.DataId,System.Boolean,StunMetrics.Reporting.UnprocessedHistogramSnapshot> getSnapshot3 = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.GetSnapshot
		              = reservoir.

		            StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool3 = .Get<StunMetrics.Metrics.Reservoirs.ReservoirPool, StunMetrics.DataId, System.Boolean, StunMetrics.Reporting.UnprocessedHistogramSnapshot>()
		        endif
                
		        StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = reservoirPool3._ExponentialReservoirPool
		        this. = constant51
		        StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool = reservoirPool3._SlidingWindowReservoirPool
		        this._ExponentialReservoirPool = _ExponentialReservoirPool
		        this._SlidingWindowReservoirPool = _SlidingWindowReservoirPool
		        return this
		        throw new System.NullReferenceException()
		    endif
            
		    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		    notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	StunMetrics.DataId EnqueueExponentialRescaleTimer(StunMetrics.DataId reservoirId, System.TimeSpan rescaleInterval)
		  = reservoirId.

		System.Double totalMilliseconds = .TotalMilliseconds
		ulong local5 = 0

		System.Double totalMilliseconds2 = .TotalMilliseconds
		  = reservoirId.
		  = rescaleInterval.

		StunMetrics.DataId dataId = .Enqueue()
		System.Byte generation = dataId.Generation
		this. = generation
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ReservoirPool
	System.Void ExponentialRescaleTick(StunMetrics.DataId timerId, StunMetrics.DataId tagData)
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = this._ExponentialReservoirPool
		System.Byte generation = tagData.Generation
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> rescale = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/RefDelegates.Rescale

		_ExponentialReservoirPool.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		return
		throw new System.NullReferenceException()


