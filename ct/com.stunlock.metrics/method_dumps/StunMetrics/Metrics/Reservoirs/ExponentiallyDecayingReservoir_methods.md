Type: ExponentiallyDecayingReservoir


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	System.Void Initialize(StunMetrics.DataId reservoirId, StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)
		System.Byte generation = reservoirId.Generation
		this._ReservoirId.Generation = generation
		System.TimeSpan rescaleInterval = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.RescaleInterval
		StunMetrics.Core.MetricPool _DataPool = reservoirPool._DataPool
		StunMetrics.Core.TimerQueue`1<StunMetrics.DataId> TimerQueue = _DataPool.<TimerQueue>k__BackingField

		System.Double totalMilliseconds = .TotalMilliseconds

		System.Double totalMilliseconds2 = .TotalMilliseconds
		StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId> _ExponentialRescaleTick = reservoirPool._ExponentialRescaleTick
		System.Byte generation2 = reservoirId.Generation

		StunMetrics.DataId dataId = .Enqueue()
		System.Byte generation3 = dataId.Generation
		this._TimerId.Generation = generation3
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool = reservoirPool._WeightedSampleArrayPool
		System.Collections.Generic.IComparer`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> instance = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer.Instance

		StunMetrics.DataId dataId2 = .NewArray()
		System.Byte generation4 = dataId2.Generation
		this. = generation4
		StunMetrics.Utils.Clock default = StunMetrics.Utils.Clock.Default

		System.Int64 seconds = default.Seconds
		this._StartTime = seconds
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	System.Void Dispose(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)
		ulong local3 = 0

		.Enter(local3) //(Boolean& taken)
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool = reservoirPool._WeightedSampleArrayPool
		  = this.

		_WeightedSampleArrayPool.ReturnArray()

		if ( != 0)
		    . = 0
		endif
        

		if (constant11 != 0)
            goto INSN_183F3B9A3
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F3B9A3:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	StunMetrics.Reporting.UnprocessedHistogramSnapshot GetSnapshot(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, StunMetrics.DataId snapshotArrayId, System.Boolean reverseValuePriority)
		ulong local6 = 0

		.Enter(local6) //(Boolean& taken)
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir> _SlidingWindowReservoirPool = reservoirPool._SlidingWindowReservoirPool
		  = snapshotArrayId.
		  = reverseValuePriority.
		  = reservoirPool.

		.CopyArray()
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = reservoirPool._ExponentialReservoirPool

		if ( != 0)
		    . = 0
		endif
        

		if (constant14 != 0)
            goto INSN_183F3BB57
        endif
		. = 0
		return constant13
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F3BB57:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	System.Void Reset(StunMetrics.Metrics.Reservoirs.ReservoirPool pool)
		ulong local3 = 0

		.Enter(local3) //(Boolean& taken)

		this.ResetReservoir(pool) //(ReservoirPool pool)

		if ( != 0)
		    . = 0
		endif
        

		if (constant4 != 0)
            goto INSN_183F3CF79
        endif
		return

		INSN_183F3CF79:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	System.Void ResetReservoir(StunMetrics.Metrics.Reservoirs.ReservoirPool pool)
		ulong local2 = 0
		this._LastUserValue = local2
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool = pool._WeightedSampleArrayPool
		  = this.

		_WeightedSampleArrayPool.ResetArray()
		this._Count = 0
		StunMetrics.Utils.Clock default = StunMetrics.Utils.Clock.Default

		System.Int64 seconds = default.Seconds
		this._StartTime = seconds
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	System.Void Update(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, System.Int64 value)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		StunMetrics.Utils.Clock default = StunMetrics.Utils.Clock.Default

		System.Int64 seconds = default.Seconds

		.Enter(local5) //(Boolean& taken)
		this._LastUserValue = value
		System.Int64 _StartTime = this._StartTime
		seconds -= _StartTime

		System.Boolean boolean = .Equals(local3) //(Double obj)

		if (boolean != False)
		    ulong local14 = 0

		    System.Int32 tickCount = System.Environment.TickCount

		    if (constant31 == 0)

		        System.Int32 int32 = System.Threading.Interlocked.Increment(tickCount) //(Int32& location)
		        System.Random random = new System.Random()

		        random..ctor(int32) //(Int32 Seed)
		        random. = random
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE
		      = tickCount.
		endif
        
		System.Int64 _Count = this._Count
		_Count += 1
		this._Count = _Count
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool = reservoirPool._WeightedSampleArrayPool
		  = this.

		System.UInt32 count = _WeightedSampleArrayPool.GetCount()
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool2 = reservoirPool._WeightedSampleArrayPool
		System.UInt32 _SegmentSize = _WeightedSampleArrayPool2._SegmentSize

		if (_Count <= _SegmentSize)
            goto INSN_183F3D3E1
        endif
		  = this.
		System.UInt32 local25 = count - 1

		T arrayElement = .GetArrayElement()

		if (_WeightedSampleArrayPool2 <= 0)
            goto INSN_183F3D3D4
        endif
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool3 = reservoirPool._WeightedSampleArrayPool
		  = this.

		_WeightedSampleArrayPool3.RemoveAt()
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool4 = reservoirPool._WeightedSampleArrayPool
		  = this.

		_WeightedSampleArrayPool4.AddToArray()

		INSN_183F3D3D4:

		INSN_183F3D3E1:
		  = this.

		_WeightedSampleArrayPool2.AddToArray()

		if ( == 0)
            goto INSN_183F3D455
        endif

		INSN_183F3D455:

		if (local32 != 0)
            goto INSN_183F3D4AB
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F3D4AB:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	System.Void Rescale(StunMetrics.Metrics.Reservoirs.ReservoirPool pool)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		.Enter(local2) //(Boolean& taken)
		System.Int64 _StartTime = this._StartTime
		StunMetrics.Utils.Clock default = StunMetrics.Utils.Clock.Default

		System.Int64 seconds = default.Seconds
		this._StartTime = seconds
		seconds -= _StartTime
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool = pool._WeightedSampleArrayPool
		System.Collections.Generic.IComparer`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> instance = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/SamplePriorityComparer.Instance

		StunMetrics.DataId dataId = .NewArray()
		System.Byte generation = dataId.Generation
		StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool2 = pool._WeightedSampleArrayPool
		  = this.

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator = .GetEnumerator()
		  = enumerator.

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator2 = .GetEnumerator()
		  = enumerator2.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		    StunMetrics.Collections.SortedListPool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> _WeightedSampleArrayPool3 = pool._WeightedSampleArrayPool

		    _WeightedSampleArrayPool3.AddToArray()
		endif
        
		local3 += 1

		.Dispose()

		if (constant63 != 0)
            goto INSN_183F3CDE9
        endif

		if (local3 == 0)
            goto INSN_183F3CD22
        endif
		System.Int32 -1 = 4294967295

		INSN_183F3CD22:

		.ReturnArray()

		System.UInt32 count = .GetCount()

		if ( == 0)
            goto INSN_183F3CDBC
        endif

		INSN_183F3CDBC:

		if (constant78 != 0)
            goto INSN_183F3CE17
        endif
		return
		throw new System.NullReferenceException()

		INSN_183F3CDE9:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183F3CE17:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	static StunMetrics.Reporting.HistogramSnapshot ProcessSnapshot(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirs, StunMetrics.Metrics.Histogram/UserValueData lastUserValue, StunMetrics.DataId snapshotArrayId, System.Int64 count, System.Boolean reverseValuePriority)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		if ( == local5)
		      = lastUserValue.
		    System.Collections.Generic.IComparer`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> instance = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer.Instance
		else
		      = lastUserValue.
		    System.Collections.Generic.IComparer`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSample> instanceReverse = StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir/WeightedSampleValueComparer.InstanceReverse
		endif
        
		  = count.

		.ChangeSorting()
		  = lastUserValue.
		  = count.

		System.UInt32 count = .GetCount()
		ulong local15 = 0
		ulong local18 = 0
		  = lastUserValue.
		  = count.

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator = .GetEnumerator()
		  = enumerator.

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator2 = .GetEnumerator()
		  = enumerator2.

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_183F3C1C7
        endif

		T current = .Current

		INSN_183F3C1C7:
		local6 += 1
		ulong local27 = 0

		.Dispose()

		if (constant53 != 0)
            goto INSN_183F3C8BB
        endif

		if (local6 == 0)
            goto INSN_183F3C266
        endif
		System.Int32 -1 = 4294967295

		INSN_183F3C266:

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator3 = .GetEnumerator()
		  = enumerator3.

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator4 = .GetEnumerator()
		  = enumerator4.

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_183F3C588
        endif

		T current2 = .Current

		if (local27 == 0)
            goto INSN_183F3C3B9
        endif

		if (local27 != count)
            goto INSN_183F3C3EB
        endif

		if ( == 0)
            goto INSN_183F3C3E2
        endif

		INSN_183F3C3B9:
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != 0)
            goto INSN_183F3C3E2
        endif

		INSN_183F3C3E2:

		INSN_183F3C3EB:

		if (local27 <= 0)
            goto INSN_183F3C56C
        endif

		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.TryFindPercentile()

		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.TryFindPercentile()

		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.TryFindPercentile()

		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.TryFindPercentile()

		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.TryFindPercentile()

		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.TryFindPercentile()

		INSN_183F3C56C:
		local27 += 1

		INSN_183F3C588:
		local29 += 1

		.Dispose()

		if (local43 != 0)
            goto INSN_183F3C8C6
        endif

		if (local29 == 0)
            goto INSN_183F3C5FF
        endif
		System.Int32 local55 = local29 - 1

		INSN_183F3C5FF:

		if (count <= 1)
            goto INSN_183F3C7AE
        endif

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator5 = .GetEnumerator()
		  = enumerator5.

		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T> enumerator6 = .GetEnumerator()
		  = enumerator6.

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_183F3C737
        endif

		T current3 = .Current

		INSN_183F3C737:

		.Dispose()

		if (local43 != 0)
            goto INSN_183F3C8D1
        endif

		INSN_183F3C7AE:
		return constant123
		throw new System.NullReferenceException()

		INSN_183F3C8BB:

		INSN_183F3C8C6:

		INSN_183F3C8D1:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	static System.Void TryFindPercentile(System.Double targetQuantile, System.Double quantile, System.Double value, System.Double prevValue, System.Nullable`1<System.Double>& percentile)
		quantile = value
		quantile = prevValue
		ulong local5 = 0

		..ctor(null) //(T value)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir
	static System.Void .cctor()

		System.TimeSpan timeSpan = System.TimeSpan.FromHours()
		StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir.RescaleInterval = timeSpan
		return


