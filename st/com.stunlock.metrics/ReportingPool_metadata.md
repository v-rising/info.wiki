Type: StunMetrics.Reporting.ReportingPool:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunMetrics.Reporting.ReportingPool/ActiveListener

	Field: _DataPool
		Type: StunMetrics.Core.MetricPool
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _SnapshotTick
		Type: StunMetrics.Core.TimerQueue`1/TickDelegate<StunMetrics.DataId>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ActiveListenerLock
		Type: StunShared.SpinLock
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ListenerIds
		Type: StunMetrics.Collections.SafeIdCollection_RWLock
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Listeners
		Type: System.Collections.Generic.Dictionary`2<StunMetrics.DataId,StunMetrics.Reporting.ReportSnapshotDelegate>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ActiveListeners
		Type: System.Collections.Generic.List`1<StunMetrics.Reporting.ReportingPool/ActiveListener>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SnapshotIds
		Type: StunMetrics.Collections.SafeIdCollection_RWLock
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _Snapshots
		Type: StunMetrics.Reporting.MetricSnapshot[]
		Offset in Defining Type: 0x98
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259C860
		Ram Offset 0x18259d460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPool
			Type: StunMetrics.Core.MetricPool
			Default Value: 
		Parameter 1:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: AddSnapshotListener:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x0259BBB0
		Ram Offset 0x18259c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: report
			Type: StunMetrics.Reporting.ReportSnapshotDelegate
			Default Value: 
	Method: SnapshotTick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0259C850
		Ram Offset 0x18259d450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: reporterId
			Type: StunMetrics.DataId
			Default Value: 
	Method: ProduceSnapshot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0259C390
		Ram Offset 0x18259cf90
		Virtual Method Slot: 65535

	Method: ReturnSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259C6F0
		Ram Offset 0x18259d2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listenerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: snapshotId
			Type: StunMetrics.DataId
			Default Value: 
	Method: HasRemainingListeners:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0259C1D0
		Ram Offset 0x18259cdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetSnapshot:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0259BC70
		Ram Offset 0x18259c870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 