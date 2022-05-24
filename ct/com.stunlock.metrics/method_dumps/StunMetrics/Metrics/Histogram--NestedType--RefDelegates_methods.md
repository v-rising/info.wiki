Type: RefDelegates


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/RefDelegates
	static StunMetrics.Collections.RefActionDelegate`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.DataId,StunMetrics.Core.MetricPool> get_Initialize()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/RefDelegates
	static StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Histogram,StunMetrics.Core.MetricPool> get_Dispose()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/RefDelegates
	static StunMetrics.Collections.RefFuncDelegate`4<StunMetrics.Metrics.Histogram,StunMetrics.Core.MetricPool,StunMetrics.Reporting.MetricSnapshot,StunMetrics.Reporting.UnprocessedHistogramSnapshot> get_CreateSnapshot()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/RefDelegates
	static StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Histogram,StunMetrics.Core.MetricPool> get_Reset()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/RefDelegates
	static System.Void DoUpdate(StunMetrics.Metrics.Histogram& histogram, StunMetrics.Metrics.Reservoirs.ReservoirPool reservoirs, System.Int64 value)

		histogram.Update(reservoirs, value) //(ReservoirPool reservoirs, Int64 value)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Histogram/RefDelegates
	static System.Void .cctor()
		StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64> refActionDelegate = new StunMetrics.Collections.RefActionDelegate`3<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.Reservoirs.ReservoirPool,System.Int64>()
		ulong local1 = 0

		refActionDelegate..ctor(local1, {'DoUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		. = refActionDelegate


