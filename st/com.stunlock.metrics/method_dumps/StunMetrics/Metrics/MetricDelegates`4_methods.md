Type: MetricDelegates`4


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDelegates`4
	static System.Void DoInitialize(T& metric, StunMetrics.Metrics.FullMetricId`1<TDef> metricId, StunMetrics.DataId metricDataId, StunMetrics.Core.MetricPool pool)



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDelegates`4
	static StunMetrics.Metrics.FullMetricId`1<TDef> DoGetDefinition(T& metric)
		metric. = 
		metric. = 
		return metric



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDelegates`4
	static System.Void DoDispose(T& metric, StunMetrics.Core.MetricPool dataPool)

		metric.Dispose(dataPool) //(MetricPool dataPool)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDelegates`4
	static TRawSnapshot DoCreateSnapshot(T& metric, StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)

		StunMetrics.Reporting.CounterSnapshot counterSnapshot = .CreateSnapshot(dataPool, snapshot) //(MetricPool dataPool, MetricSnapshot snapshot)
		metric. = constant2
		return metric



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDelegates`4
	static System.Void DoReset(T& metric, StunMetrics.Core.MetricPool dataPool)

		metric.Reset(dataPool) //(MetricPool dataPool)
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.MetricDelegates`4
	static System.Void .cctor()
		StunMetrics.Collections.RefActionDelegate`4<T,StunMetrics.Metrics.FullMetricId`1<TDef>,StunMetrics.DataId,StunMetrics.Core.MetricPool> refActionDelegate = new StunMetrics.Collections.RefActionDelegate`4<T,StunMetrics.Metrics.FullMetricId`1<TDef>,StunMetrics.DataId,StunMetrics.Core.MetricPool>()

		refActionDelegate..ctor()
		. = refActionDelegate
		StunMetrics.Collections.RefFuncDelegate`2<T,StunMetrics.Metrics.FullMetricId`1<TDef>> refFuncDelegate = new StunMetrics.Collections.RefFuncDelegate`2<T,StunMetrics.Metrics.FullMetricId`1<TDef>>()

		refFuncDelegate..ctor()
		 += 8
		. = refFuncDelegate
		StunMetrics.Collections.RefActionDelegate`2<T,StunMetrics.Core.MetricPool> refActionDelegate2 = new StunMetrics.Collections.RefActionDelegate`2<T,StunMetrics.Core.MetricPool>()

		refActionDelegate2..ctor()
		 += 16
		. = refActionDelegate2
		StunMetrics.Collections.RefFuncDelegate`4<T,StunMetrics.Core.MetricPool,StunMetrics.Reporting.MetricSnapshot,TRawSnapshot> refFuncDelegate2 = new StunMetrics.Collections.RefFuncDelegate`4<T,StunMetrics.Core.MetricPool,StunMetrics.Reporting.MetricSnapshot,TRawSnapshot>()

		refFuncDelegate2..ctor()
		 += 24
		. = refFuncDelegate2
		StunMetrics.Collections.RefActionDelegate`2<T,StunMetrics.Core.MetricPool> refActionDelegate3 = new StunMetrics.Collections.RefActionDelegate`2<T,StunMetrics.Core.MetricPool>()

		refActionDelegate3..ctor()
		 += 32
		. = refActionDelegate3


