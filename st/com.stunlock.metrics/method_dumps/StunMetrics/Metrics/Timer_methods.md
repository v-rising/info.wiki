Type: Timer


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition> get_MetricId()
		this._ActiveTimerSessionsCounter = 
		this._MeterId.Generation = 
		this.<MetricId>k__BackingField = 
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	System.Void set_MetricId(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition> value)
		  = value.
		this.<MetricId>k__BackingField = constant1
		  = value.



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	System.Void Initialize(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition> metricId, StunMetrics.DataId metricDataId, StunMetrics.Core.MetricPool dataPool)
		ulong local4 = 0
		  = metricId.
		this.<MetricId>k__BackingField = constant15
		ulong local5 = 0
		  = metricId.



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	System.Void Reset(StunMetrics.Core.MetricPool dataPool)
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter,StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot,StunMetrics.Reporting.MeterSnapshot> Meters = dataPool.<Meters>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool = Meters.<Pool>k__BackingField
		System.Byte generation = this._MeterId.Generation
		  = .

		Pool.Do<StunMetrics.Core.MetricPool>()
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot> Histograms = dataPool.<Histograms>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool2 = Histograms.<Pool>k__BackingField
		System.Byte generation2 = this._HistogramId.Generation
		  = .

		Pool2.Do<StunMetrics.Core.MetricPool>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	StunMetrics.Reporting.UnprocessedTimerSnapshot CreateSnapshot(StunMetrics.Core.MetricPool dataPool, StunMetrics.Reporting.MetricSnapshot snapshot)
		  = snapshot.
		StunMetrics.MetricConfig local3 = dataPool.Config
		  = .

		StunMetrics.Core.MetricPool local5 = .Get<StunMetrics.Core.MetricPool, StunMetrics.Reporting.MetricSnapshot, StunMetrics.Reporting.MeterSnapshot>()
		StunMetrics.MetricConfig local7 = local5.Config
		System.Int32 local8 = local5.Config.ContextCapacity
		  = snapshot.
		System.String local9 = local5.Config.BaseContextName
		  = dataPool.
		  = .

		StunMetrics.Core.MetricPool local11 = .Get<StunMetrics.Core.MetricPool, StunMetrics.Reporting.MetricSnapshot, StunMetrics.Reporting.UnprocessedHistogramSnapshot>()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	System.Void Dispose(StunMetrics.Core.MetricPool dataPool)
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter,StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot,StunMetrics.Reporting.MeterSnapshot> Meters = dataPool.<Meters>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool = Meters.<Pool>k__BackingField
		System.Byte generation = this._MeterId.Generation
		  = .

		Pool.Do<StunMetrics.Core.MetricPool>()
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter,StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot,StunMetrics.Reporting.MeterSnapshot> Meters2 = dataPool.<Meters>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool2 = Meters2.<Pool>k__BackingField
		System.Byte generation2 = this._MeterId.Generation

		Pool2.Return()
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot> Histograms = dataPool.<Histograms>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool3 = Histograms.<Pool>k__BackingField
		System.Byte generation3 = this._HistogramId.Generation
		  = .

		Pool3.Do<StunMetrics.Core.MetricPool>()
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot> Histograms2 = dataPool.<Histograms>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool4 = Histograms2.<Pool>k__BackingField
		System.Byte generation4 = this._HistogramId.Generation

		Pool4.Return()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	System.Void Record(StunMetrics.Core.MetricPool dataPool, System.Int64 duration, StunMetrics.TimeUnit unit)
		System.Int32 local4 = unit.value__

		System.Int64 int64 = StunMetrics.Utils.TimeUnitExtensions.Convert()
		duration = int64
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Meter,StunMetrics.Metrics.MeterDefinition,StunMetrics.Reporting.MeterSnapshot,StunMetrics.Reporting.MeterSnapshot> Meters = dataPool.<Meters>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool = Meters.<Pool>k__BackingField
		System.Byte generation = this._MeterId.Generation
		StunMetrics.Collections.RefActionDelegate`2<StunMetrics.Metrics.Meter,System.Int64> mark = StunMetrics.Metrics.Meter/RefDelegates.Mark

		Pool.Do<System.Int64>()
		StunMetrics.Metrics.MetricDictionary`4<StunMetrics.Metrics.Histogram,StunMetrics.Metrics.HistogramDefinition,StunMetrics.Reporting.UnprocessedHistogramSnapshot,StunMetrics.Reporting.HistogramSnapshot> Histograms = dataPool.<Histograms>k__BackingField
		StunMetrics.Collections.ReferencePool`1<T> Pool2 = Histograms.<Pool>k__BackingField
		System.Byte generation2 = this._HistogramId.Generation
		  = .

		Pool2.Do<StunMetrics.Metrics.Reservoirs.ReservoirPool, System.Int64>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	System.Void NewContext()
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Timer
	System.Void ContextDisposed(StunMetrics.Core.MetricPool dataPool, System.Int64 duration, StunMetrics.TimeUnit unit)

		this.Record(dataPool, duration, unit) //(MetricPool dataPool, Int64 duration, TimeUnit unit)
		return


