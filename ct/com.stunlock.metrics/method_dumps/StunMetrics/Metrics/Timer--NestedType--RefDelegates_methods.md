Type: RefDelegates


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer/RefDelegates
	static System.Void DoRecord(StunMetrics.Metrics.Timer& timer, StunMetrics.Core.MetricPool dataPool, System.Int64 duration, StunMetrics.TimeUnit unit)

		timer.Record(dataPool, duration, unit) //(MetricPool dataPool, Int64 duration, TimeUnit unit)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer/RefDelegates
	static System.Void DoNewContext(StunMetrics.Metrics.Timer& timer)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer/RefDelegates
	static System.Void DoContextDisposed(StunMetrics.Metrics.Timer& timer, StunMetrics.Core.MetricPool dataPool, System.Int64 duration, StunMetrics.TimeUnit unit)

		timer.Record(dataPool, duration, unit) //(MetricPool dataPool, Int64 duration, TimeUnit unit)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer/RefDelegates
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Timer,StunMetrics.Core.MetricPool,System.Int64,StunMetrics.TimeUnit> refActionDelegate = new StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Timer,StunMetrics.Core.MetricPool,System.Int64,StunMetrics.TimeUnit>()
		ulong local1 = 0

		refActionDelegate..ctor(local1, {'DoRecord' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		StunMetrics.Metrics.Timer/RefDelegates.Record = refActionDelegate
		StunMetrics.Collections.RefActionDelegate`1<StunMetrics.Metrics.Timer> refActionDelegate2 = new StunMetrics.Collections.RefActionDelegate`1<StunMetrics.Metrics.Timer>()
		ulong local3 = 0

		refActionDelegate2..ctor(local3, {'DoNewContext' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		StunMetrics.Metrics.Timer/RefDelegates.Record = refActionDelegate2
		StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Timer,StunMetrics.Core.MetricPool,System.Int64,StunMetrics.TimeUnit> refActionDelegate3 = new StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Timer,StunMetrics.Core.MetricPool,System.Int64,StunMetrics.TimeUnit>()
		ulong local5 = 0

		refActionDelegate3..ctor(local5, {'DoContextDisposed' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		StunMetrics.Metrics.Timer/RefDelegates.Record = refActionDelegate3


