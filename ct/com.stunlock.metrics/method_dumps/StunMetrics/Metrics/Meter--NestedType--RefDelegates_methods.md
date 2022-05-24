Type: RefDelegates


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Meter,StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>,StunMetrics.DataId,StunMetrics.Core.MetricPool> get_Initialize()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter,StunMetrics.Core.MetricPool> get_Dispose()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static StunMetrics.Collections.RefFuncDelegate`4<StunMetrics.Metrics.Meter,StunMetrics.Core.MetricPool,StunMetrics.Reporting.MetricSnapshot,StunMetrics.Reporting.MeterSnapshot> get_CreateSnapshot()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter,StunMetrics.Core.MetricPool> get_Reset()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static System.Void DoMark(StunMetrics.Metrics.Meter& meter, System.Int64 count)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static System.Void DoMarkItem(StunMetrics.Metrics.Meter& meter, StunMetrics.Core.MetricPool dataPool, System.String item, System.Int64 count)

		meter.Mark(dataPool, item, count) //(MetricPool dataPool, String item, Int64 count)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static System.Void DoTick(StunMetrics.Metrics.Meter& meter, StunMetrics.Core.MetricPool dataPool)

		meter.Tick(dataPool) //(MetricPool dataPool)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Meter/RefDelegates
	static System.Void .cctor()
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter,System.Int64> refActionDelegate = new StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter,System.Int64>()
		ulong local1 = 0

		refActionDelegate..ctor(local1, {'DoMark' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		StunMetrics.Metrics.Meter/RefDelegates.Mark = refActionDelegate
		StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Meter,StunMetrics.Core.MetricPool,System.String,System.Int64> refActionDelegate2 = new StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Meter,StunMetrics.Core.MetricPool,System.String,System.Int64>()
		ulong local3 = 0

		refActionDelegate2..ctor(local3, {'DoMarkItem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		StunMetrics.Metrics.Meter/RefDelegates.Mark = refActionDelegate2
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter,StunMetrics.Core.MetricPool> refActionDelegate3 = new StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter,StunMetrics.Core.MetricPool>()
		ulong local5 = 0

		refActionDelegate3..ctor(local5, {'DoTick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		StunMetrics.Metrics.Meter/RefDelegates.Mark = refActionDelegate3


