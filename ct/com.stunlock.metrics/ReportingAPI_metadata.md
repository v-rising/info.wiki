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
		File Offset 0x00CA6D70
		Ram Offset 0x180ca7f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registry
			Type: StunMetrics.Core.MetricRegistry
			Default Value: 
	Method: AddSnapshotListener:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x03F44C60
		Ram Offset 0x183f45e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: report
			Type: StunMetrics.Reporting.ReportSnapshotDelegate
			Default Value: 
	Method: ReturnSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F44D80
		Ram Offset 0x183f45f80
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
		File Offset 0x03F44E00
		Ram Offset 0x183f46000
		Virtual Method Slot: 65535
