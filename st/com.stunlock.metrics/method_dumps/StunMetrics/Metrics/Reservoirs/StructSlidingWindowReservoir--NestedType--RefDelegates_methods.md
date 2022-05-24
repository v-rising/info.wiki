Type: RefDelegates


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates
	static System.Void DoInitialize(StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir& reservoir, StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)

		reservoir.Initialize(reservoirPool) //(ReservoirPool reservoirPool)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates
	static System.Void DoDispose(StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir& reservoir, StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)

		reservoir.Dispose(reservoirPool) //(ReservoirPool reservoirPool)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates
	static System.Void DoReset(StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir& reservoir, StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool)

		reservoir.Reset(reservoirPool) //(ReservoirPool reservoirPool)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates
	static System.Void DoUpdate(StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir& reservoir, StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, System.Int64 value)

		reservoir.Update(reservoirPool, value) //(ReservoirPool reservoirPool, Int64 value)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates
	static StunMetrics.Reporting.UnprocessedHistogramSnapshot DoGetSnapshot(StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir& reservoir, StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirPool, StunMetrics.DataId snapshotArrayId, System.Boolean reverseValuePriority)
		  = reverseValuePriority.

		StunMetrics.Reporting.UnprocessedHistogramSnapshot snapshot = .GetSnapshot()
		StunMetrics.Metrics.Reservoirs.ReservoirType _ReservoirType = snapshot._ReservoirType
		reservoir._Count = constant4
		StunMetrics.Metrics.Histogram/UserValueData _LastUserValue = snapshot._LastUserValue
		reservoir._ArrayId.Generation = _ReservoirType
		reservoir. = _LastUserValue
		return reservoir



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates
	static System.Void .cctor()
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> refActionDelegate = new StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		ulong local1 = 0

		refActionDelegate..ctor(local1, {'DoInitialize' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Initialize = refActionDelegate
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> refActionDelegate2 = new StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		ulong local3 = 0

		refActionDelegate2..ctor(local3, {'DoDispose' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Initialize = refActionDelegate2
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool> refActionDelegate3 = new StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool>()
		ulong local5 = 0

		refActionDelegate3..ctor(local5, {'DoReset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Initialize = refActionDelegate3
		StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> refActionDelegate4 = new StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64>()
		ulong local7 = 0

		refActionDelegate4..ctor(local7, {'DoUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Initialize = refActionDelegate4
		StunMetrics.Collections.RefFuncDelegate`5<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,StunMetrics.DataId,System.Boolean,StunMetrics.Reporting.UnprocessedHistogramSnapshot> refFuncDelegate = new StunMetrics.Collections.RefFuncDelegate`5<StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir,StunMetrics.Metrics.Reservoirs.ReservoirPool,StunMetrics.DataId,System.Boolean,StunMetrics.Reporting.UnprocessedHistogramSnapshot>()
		ulong local9 = 0

		refFuncDelegate..ctor(local9, {'DoGetSnapshot' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 32
		StunMetrics.Metrics.Reservoirs.StructSlidingWindowReservoir/RefDelegates.Initialize = refFuncDelegate


