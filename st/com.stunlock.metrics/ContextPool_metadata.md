Type: StunMetrics.Metrics.ContextPool:
	Base Class: 
		System.Object

	Interfaces:

	Field: _DataPool
		Type: StunMetrics.Core.MetricPool
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BaseContext
		Type: StunMetrics.MetricContext
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Contexts
		Type: StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SnapshotContextLock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <ContextListSystem>k__BackingField
		Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_ContextListSystem:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_ContextListSystem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E920
		Ram Offset 0x18087f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0258F480
		Ram Offset 0x182590080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258F410
		Ram Offset 0x182590010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: contextId
			Type: StunMetrics.ContextId
			Default Value: 
	Method: FillSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0258F0F0
		Ram Offset 0x18258fcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: CreateRootContext:
		Accessibility: Assembly
		Return Type: StunMetrics.DataId
		File Offset 0x0258F050
		Ram Offset 0x18258fc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseDefinition
			Type: StunMetrics.ContextDefinition
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x0258F340
		Ram Offset 0x18258ff40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: definition
			Type: StunMetrics.ContextDefinition
			Default Value: 