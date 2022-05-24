Type: StunMetrics.Metrics.MetricDictionary`4:
	Base Class: 
		System.Object

	Interfaces:

	Field: <ActiveMetrics>k__BackingField
		Type: StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId,T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <Pool>k__BackingField
		Type: StunMetrics.Collections.ReferencePool`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <ContextLists>k__BackingField
		Type: StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId,StunMetrics.Collections.ListNodeId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _DataPool
		Type: StunMetrics.Core.MetricPool
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ContextLock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _SyncMetricIdLock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_ActiveMetrics:
		Accessibility: Public
		Return Type: StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId, T>
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_ActiveMetrics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.DictionaryPool`2<StunMetrics.Metrics.MetricId, T>
			Default Value: 
	Method: get_Pool:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ReferencePool`1<T>
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_Pool:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.ReferencePool`1<T>
			Default Value: 
	Method: get_ContextLists:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId, StunMetrics.Collections.ListNodeId>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_ContextLists:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.SafeDictionary`2<StunMetrics.ContextId, StunMetrics.Collections.ListNodeId>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05043D10
		Ram Offset 0x185044910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x05042900
		Ram Offset 0x185043500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.Metrics.FullMetricId`1<TDef>
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x050426C0
		Ram Offset 0x1850432c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.Metrics.FullMetricId`1<TDef>
			Default Value: 
		Parameter 1:
			Name: added
			Type: System.Boolean
			Default Value: 
	Method: GetOrAdd_Internal:
		Accessibility: Private
		Return Type: StunMetrics.DataId
		File Offset 0x05041B40
		Ram Offset 0x185042740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<TDef>
			Default Value: 
		Parameter 1:
			Name: added
			Type: System.Boolean
			Default Value: 
	Method: MetricAdded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050430D0
		Ram Offset 0x185043cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<TDef>
			Default Value: 
		Parameter 1:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
	Method: AddMetricToContextList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05040500
		Ram Offset 0x185041100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<TDef>
			Default Value: 
		Parameter 1:
			Name: metricDataId
			Type: StunMetrics.DataId
			Default Value: 
	Method: FillSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05041170
		Ram Offset 0x185041d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021A57F0
		Ram Offset 0x1821a63f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`2<T, T1>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021A5930
		Ram Offset 0x1821a6530
		Virtual Method Slot: 5

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`3<T, T1, T2>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021A5880
		Ram Offset 0x1821a6480
		Virtual Method Slot: 6

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`4<T, T1, T2, T3>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
		Parameter 4:
			Name: param3
			Type: T3
			Default Value: 