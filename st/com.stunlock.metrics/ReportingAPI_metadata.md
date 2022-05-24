Type: StunMetrics.Reporting.ReportingAPI:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Registry
		Type: StunMetrics.Core.MetricRegistry
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDCD60
		Ram Offset 0x180bdd960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registry
			Type: StunMetrics.Core.MetricRegistry
			Default Value: 
	Method: AddSnapshotListener:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x0259B9C0
		Ram Offset 0x18259c5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: report
			Type: StunMetrics.Reporting.ReportSnapshotDelegate
			Default Value: 
	Method: ReturnSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259BAE0
		Ram Offset 0x18259c6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listenerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: snapshotId
			Type: StunMetrics.DataId
			Default Value: 
	Method: TriggerManualSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0259BB60
		Ram Offset 0x18259c760
		Virtual Method Slot: 65535
