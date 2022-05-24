Type: StructSlidingWindowReservoir


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir
	System.Void Initialize(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)
		StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool = reservoirPool._UserValueArrayPool

		StunMetrics.DataId dataId = .NewArray()
		System.Byte generation = dataId.Generation
		this._ArrayId.Generation = generation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir
	System.Void Dispose(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)
		StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool = reservoirPool._UserValueArrayPool
		System.Byte generation = this._ArrayId.Generation

		_UserValueArrayPool.ReturnArray()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir
	System.Void Reset(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)
		StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool = reservoirPool._UserValueArrayPool
		System.Byte generation = this._ArrayId.Generation

		_UserValueArrayPool.ResetArray()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir
	System.Void Update(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, System.Int64 value)
		this._LastUserValue = value
		this._Count = 
		StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool = reservoirPool._UserValueArrayPool
		System.Byte generation = this._ArrayId.Generation

		_UserValueArrayPool.SetElementAt()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir
	StunMetrics.Reporting.UnprocessedHistogramSnapshot GetSnapshot(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, StunMetrics.DataId snapshotArrayId, System.Boolean reverseValuePriority)
		  = snapshotArrayId.
		  = reverseValuePriority.
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.ExponentiallyDecayingReservoir> _ExponentialReservoirPool = reservoirPool._ExponentialReservoirPool

		.CopyArray()
		StunMetrics.Collections.ReferencePool`1<StunMetrics.Metrics.Reservoirs.StructUniformReservoir> _UniformReservoirPool = reservoirPool._UniformReservoirPool
		ulong local6 = 0
		this._Count = local6
		this._ArrayId = local6
		this._ArrayId.Generation = local6
		this._LastUserValue = local6
		this. = local6
		this. = local6
		this. = local6
		this._ArrayId = snapshotArrayId
		  = reverseValuePriority.
		this. = local6
		this. = 0
		this. = _UniformReservoirPool
		this. = constant10
		this._ArrayId.Generation = 2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir
	static StunMetrics.Reporting.HistogramSnapshot ProcessSnapshot(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirs, StunMetrics.Metrics.Histogram/UserValueData lastUserValue, StunMetrics.DataId snapshotArrayId, System.Int64 count, System.Boolean reverseValuePriority)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		  = lastUserValue.
		  = local5.

		System.Int64 int64 = System.Math.Min()
		  = lastUserValue.

		if ( == local6)
		    System.Collections.Generic.IComparer`1<StunMetrics.Metrics.Histogram/UserValueData> comparer = StunMetrics.Metrics.Histogram/UserValueData.Comparer
		else
		    System.Collections.Generic.IComparer`1<StunMetrics.Metrics.Histogram/UserValueData> reverseComparer = StunMetrics.Metrics.Histogram/UserValueData.ReverseComparer
		endif
        
		  = count.

		.SortArray()
		ulong local22 = 0

		if (int64 == constant36)
            goto INSN_1825A0FFB
        endif
		  = lastUserValue.
		  = count.

		StunMetrics.Metrics.Histogram/UserValueData elementAt = .GetElementAt()
		  = lastUserValue.
		  = count.
		System.Int64 local28 = int64 - 1

		StunMetrics.Metrics.Histogram/UserValueData elementAt2 = .GetElementAt()

		if ( != local6)
            goto INSN_1825A0A79
        endif

		INSN_1825A0A79:
		  = count.

		System.Double percentileValue = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir.GetPercentileValue()
		  = count.

		System.Double percentileValue2 = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir.GetPercentileValue()
		  = count.

		System.Double percentileValue3 = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir.GetPercentileValue()
		  = count.

		System.Double percentileValue4 = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir.GetPercentileValue()
		  = count.

		System.Double percentileValue5 = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir.GetPercentileValue()
		  = count.

		System.Double percentileValue6 = StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir.GetPercentileValue()
		  = lastUserValue.
		  = count.

		StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator<T> enumerator = .GetEnumerator()
		  = enumerator.

		StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator<T> enumerator2 = .GetEnumerator()
		  = enumerator2.

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1825A0CE5
        endif

		StunMetrics.Metrics.Histogram/UserValueData current = .Current

		INSN_1825A0CE5:
		local6 += 1

		.Dispose()

		if (constant66 != 0)
            goto INSN_1825A11CE
        endif

		if (local6 == 0)
            goto INSN_1825A0DCA
        endif
		System.Int32 -1 = 4294967295

		INSN_1825A0DCA:

		if (int64 <= constant73)
            goto INSN_1825A0FFB
        endif

		StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator<T> enumerator3 = .GetEnumerator()
		  = enumerator3.

		StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator<T> enumerator4 = .GetEnumerator()
		  = enumerator4.

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1825A0F16
        endif

		StunMetrics.Metrics.Histogram/UserValueData current2 = .Current
		ulong local53 = 0

		System.Double double = System.Math.Pow(local53, local22) //(Double x, Double y)

		INSN_1825A0F16:

		.Dispose()

		if (constant95 != 0)
            goto INSN_1825A11D9
        endif
		System.Int64 local57 = int64 - 1

		INSN_1825A0FFB:
		ulong local59 = 0

		..ctor()
		ulong local60 = 0
		percentileValue = percentileValue2

		..ctor()
		ulong local61 = 0
		percentileValue = percentileValue3

		..ctor()
		ulong local62 = 0
		percentileValue = percentileValue4

		..ctor()
		ulong local63 = 0

		..ctor()
		ulong local64 = 0

		..ctor()
		return constant94
		throw new System.NullReferenceException()

		INSN_1825A11CE:

		INSN_1825A11D9:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir
	static System.Double GetPercentileValue(StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, StunMetrics.DataId arrayId, System.Double percentile, System.UInt32 sampleSize)

		if (sampleSize != 0)
		    System.UInt32 local4 = sampleSize + 1
		    ulong local5 = 0
		    StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool = reservoirPool._UserValueArrayPool
		    System.UInt32 _SegmentSize = _UserValueArrayPool._SegmentSize

		    if (sampleSize < _SegmentSize)
		        System.UInt32 local8 = sampleSize - 1
		        System.Byte generation = arrayId.Generation

		        StunMetrics.Metrics.Histogram/UserValueData elementAt = _UserValueArrayPool.GetElementAt()
		        StunMetrics.Collections.ArrayPool`1<StunMetrics.Metrics.Histogram/UserValueData> _UserValueArrayPool2 = reservoirPool._UserValueArrayPool
		        System.Byte generation2 = arrayId.Generation
		        local8 = sampleSize

		        StunMetrics.Metrics.Histogram/UserValueData elementAt2 = _UserValueArrayPool2.GetElementAt()
		        return local5
		    endif
            
		    System.Byte generation3 = arrayId.Generation

		    StunMetrics.Metrics.Histogram/UserValueData elementAt3 = _UserValueArrayPool.GetElementAt()
		endif
        
		throw new System.NullReferenceException()


