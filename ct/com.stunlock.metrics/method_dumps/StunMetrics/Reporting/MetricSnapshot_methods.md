Type: MetricSnapshot


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	StunMetrics.DataId get_SnapshotId()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void set_SnapshotId(StunMetrics.DataId value)
		System.Byte generation = value.Generation
		this.<SnapshotId>k__BackingField.Generation = generation
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void set_BaseContextId(StunMetrics.ContextId value)
		  = value.
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void .ctor(StunMetrics.MetricConfig config)
		ulong local2 = 0

		base..ctor()
		StunMetrics.Collections.ListSystem`1<StunMetrics.DataId> listSystem = new StunMetrics.Collections.ListSystem`1<StunMetrics.DataId>()
		local2 += ListSystem`1

		listSystem..ctor(local2) //(Int32 capacity)
		this._ListSystem = listSystem
		System.Collections.Generic.IEqualityComparer`1<T> comparerInstance = StunMetrics.Utils.EqualityHelper`1.ComparerInstance
		System.Collections.Generic.Dictionary`2<StunMetrics.ContextId,StunMetrics.ContextDefinition> dictionary = new System.Collections.Generic.Dictionary`2<StunMetrics.ContextId,StunMetrics.ContextDefinition>()

		dictionary..ctor()
		this.Contexts = dictionary
		System.Collections.Generic.IEqualityComparer`1<StunMetrics.Metrics.FullMetricId`1<TDef>> equalityComparer = StunMetrics.Metrics.FullMetricId`1.EqualityComparer
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>,StunMetrics.Reporting.GaugeSnapshot> dictionary2 = new System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>,StunMetrics.Reporting.GaugeSnapshot>()

		dictionary2..ctor()
		this.Gauges = dictionary2
		System.Collections.Generic.IEqualityComparer`1<StunMetrics.Metrics.FullMetricId`1<TDef>> equalityComparer2 = StunMetrics.Metrics.FullMetricId`1.EqualityComparer
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>,StunMetrics.Reporting.MeterSnapshot> dictionary3 = new System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>,StunMetrics.Reporting.MeterSnapshot>()

		dictionary3..ctor()
		this.Meters = dictionary3
		System.Int32 timerCapacity_SlidingWindow = config.TimerCapacity_SlidingWindow
		System.Collections.Generic.IEqualityComparer`1<StunMetrics.Metrics.FullMetricId`1<TDef>> equalityComparer3 = StunMetrics.Metrics.FullMetricId`1.EqualityComparer
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>,StunMetrics.Reporting.TimerSnapshot> dictionary4 = new System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>,StunMetrics.Reporting.TimerSnapshot>()

		dictionary4..ctor(timerCapacity_SlidingWindow, equalityComparer3) //(Int32 capacity, IEqualityComparer`1 comparer)
		this.Timers = dictionary4
		System.Collections.Generic.IEqualityComparer`1<StunMetrics.Metrics.FullMetricId`1<TDef>> equalityComparer4 = StunMetrics.Metrics.FullMetricId`1.EqualityComparer
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>,StunMetrics.Reporting.CounterSnapshot> dictionary5 = new System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>,StunMetrics.Reporting.CounterSnapshot>()

		dictionary5..ctor()
		this.Counters = dictionary5
		System.Int32 histogramCapacity_SlidingWindow = config.HistogramCapacity_SlidingWindow
		System.Collections.Generic.IEqualityComparer`1<StunMetrics.Metrics.FullMetricId`1<TDef>> equalityComparer5 = StunMetrics.Metrics.FullMetricId`1.EqualityComparer
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.Reporting.HistogramSnapshot> dictionary6 = new System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.Reporting.HistogramSnapshot>()

		dictionary6..ctor(histogramCapacity_SlidingWindow, equalityComparer5) //(Int32 capacity, IEqualityComparer`1 comparer)
		this.Histograms = dictionary6
		System.Collections.Generic.IEqualityComparer`1<T> comparerInstance2 = StunMetrics.Utils.EqualityHelper`1.ComparerInstance
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.MeterSnapshot/SetItem> dictionary7 = new System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.MeterSnapshot/SetItem>()

		dictionary7..ctor()
		this._MeterSetItems = dictionary7
		System.Collections.Generic.IEqualityComparer`1<T> comparerInstance3 = StunMetrics.Utils.EqualityHelper`1.ComparerInstance
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.MetricId,StunMetrics.Collections.ListNodeId> dictionary8 = new System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.MetricId,StunMetrics.Collections.ListNodeId>()

		dictionary8..ctor()
		this._CounterSetItemLists = dictionary8
		System.Collections.Generic.IEqualityComparer`1<T> comparerInstance4 = StunMetrics.Utils.EqualityHelper`1.ComparerInstance
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.CounterSnapshot/SetItem> dictionary9 = new System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.CounterSnapshot/SetItem>()

		dictionary9..ctor()
		this._CounterSetItems = dictionary9



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void InitializeNewSnapshot(StunMetrics.DataId snapshotId, StunMetrics.ContextId baseContextId)
		StunMetrics.Collections.ListSystem`1<StunMetrics.DataId> _ListSystem = this._ListSystem

		_ListSystem.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.ContextId,StunMetrics.ContextDefinition> contexts = this.Contexts

		contexts.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>,StunMetrics.Reporting.GaugeSnapshot> gauges = this.Gauges

		gauges.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>,StunMetrics.Reporting.MeterSnapshot> meters = this.Meters

		meters.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>,StunMetrics.Reporting.TimerSnapshot> timers = this.Timers

		timers.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>,StunMetrics.Reporting.CounterSnapshot> counters = this.Counters

		counters.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.Reporting.HistogramSnapshot> histograms = this.Histograms

		histograms.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.MeterSnapshot/SetItem> _MeterSetItems = this._MeterSetItems

		_MeterSetItems.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.CounterSnapshot/SetItem> _CounterSetItems = this._CounterSetItems

		_CounterSetItems.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.MetricId,StunMetrics.Collections.ListNodeId> _CounterSetItemLists = this._CounterSetItemLists

		_CounterSetItemLists.Clear()
		System.Byte generation = snapshotId.Generation
		this.<SnapshotId>k__BackingField.Generation = generation
		  = baseContextId.
		this. = generation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void Clear()
		StunMetrics.Collections.ListSystem`1<StunMetrics.DataId> _ListSystem = this._ListSystem

		_ListSystem.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.ContextId,StunMetrics.ContextDefinition> contexts = this.Contexts

		contexts.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>,StunMetrics.Reporting.GaugeSnapshot> gauges = this.Gauges

		gauges.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>,StunMetrics.Reporting.MeterSnapshot> meters = this.Meters

		meters.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>,StunMetrics.Reporting.TimerSnapshot> timers = this.Timers

		timers.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>,StunMetrics.Reporting.CounterSnapshot> counters = this.Counters

		counters.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.Reporting.HistogramSnapshot> histograms = this.Histograms

		histograms.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.MeterSnapshot/SetItem> _MeterSetItems = this._MeterSetItems

		_MeterSetItems.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.CounterSnapshot/SetItem> _CounterSetItems = this._CounterSetItems

		_CounterSetItems.Clear()
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.MetricId,StunMetrics.Collections.ListNodeId> _CounterSetItemLists = this._CounterSetItemLists

		_CounterSetItemLists.Clear()
		ulong local11 = 0
		this. = local11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddContext(StunMetrics.ContextId contextId, StunMetrics.ContextDefinition definition)
		System.Collections.Generic.Dictionary`2<StunMetrics.ContextId,StunMetrics.ContextDefinition> contexts = this.Contexts
		  = contextId.

		contexts.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddSubMeter(StunMetrics.Collections.ListNodeId& listStartNode, StunMetrics.Reporting.MeterSnapshot/SetItem snapshot)
		StunMetrics.Collections.ListSystem`1<StunMetrics.DataId> _ListSystem = this._ListSystem
		ulong local4 = 0
		ulong local5 = 0

		StunMetrics.Collections.ListNodeId listNodeId = _ListSystem.Add(listStartNode, local4, local5) //(ListNodeId& toList, T value, Int32 order)
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.MeterSnapshot/SetItem> _MeterSetItems = this._MeterSetItems
		StunMetrics.Reporting.MeterSnapshot/Data data = snapshot.Data
		System.Double oneMinuteRate = snapshot.Data.OneMinuteRate

		_MeterSetItems.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddCounterSetItem(StunMetrics.Collections.ListNodeId& listStartNode, StunMetrics.Reporting.CounterSnapshot/SetItem snapshot)
		StunMetrics.Collections.ListSystem`1<StunMetrics.DataId> _ListSystem = this._ListSystem
		ulong local4 = 0
		ulong local5 = 0

		StunMetrics.Collections.ListNodeId listNodeId = _ListSystem.Add(listStartNode, local4, local5) //(ListNodeId& toList, T value, Int32 order)
		System.Collections.Generic.Dictionary`2<StunMetrics.Collections.ListNodeId,StunMetrics.Reporting.CounterSnapshot/SetItem> _CounterSetItems = this._CounterSetItems

		_CounterSetItems.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition> metricId, StunMetrics.Reporting.GaugeSnapshot snapshot)
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.GaugeDefinition>,StunMetrics.Reporting.GaugeSnapshot> gauges = this.Gauges
		  = metricId.

		gauges.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition> metricId, StunMetrics.Reporting.MeterSnapshot snapshot)
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.MeterDefinition>,StunMetrics.Reporting.MeterSnapshot> local3 = this.Meters
		  = snapshot.
		  = snapshot.
		  = metricId.



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition> metricId, StunMetrics.Reporting.TimerSnapshot snapshot)
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>,StunMetrics.Reporting.TimerSnapshot> timers = this.Timers
		System.Int64 activeSessions = snapshot.ActiveSessions
		  = snapshot.
		  = snapshot.
		System.Nullable`1<System.Double> percentile999 = snapshot.Histogram.Percentile999
		  = metricId.
		  = metricId.

		timers.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition> metricId, StunMetrics.Reporting.CounterSnapshot snapshot)
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.CounterDefinition>,StunMetrics.Reporting.CounterSnapshot> counters = this.Counters
		  = metricId.

		counters.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.MetricSnapshot
	System.Void AddSnapshot(StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition> metricId, StunMetrics.Reporting.HistogramSnapshot snapshot)
		System.Collections.Generic.Dictionary`2<StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.HistogramDefinition>,StunMetrics.Reporting.HistogramSnapshot> local3 = this.Histograms
		System.Double local4 = snapshot.Max
		System.Double local6 = snapshot.Mean
		System.Boolean local7 = snapshot.Median.has_value
		System.Boolean local8 = snapshot.Percentile75.has_value
		System.Boolean local9 = snapshot.Percentile95.has_value
		System.Boolean local10 = snapshot.Percentile98.has_value
		System.Boolean local11 = snapshot.Percentile99.has_value
		System.Boolean local12 = snapshot.Percentile999.has_value
		  = metricId.


