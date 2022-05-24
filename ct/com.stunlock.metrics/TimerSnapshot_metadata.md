Type: StunMetrics.Reporting.TimerSnapshot:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Rate
		Type: StunMetrics.Reporting.MeterSnapshot/Data
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Histogram
		Type: StunMetrics.Reporting.HistogramSnapshot
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ActiveSessions
		Type: System.Int64
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F4A420
		Ram Offset 0x183f4b620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rate
			Type: StunMetrics.Reporting.MeterSnapshot
			Default Value: 
		Parameter 1:
			Name: histogram
			Type: StunMetrics.Reporting.HistogramSnapshot
			Default Value: 
		Parameter 2:
			Name: activeSessions
			Type: System.Int64
			Default Value: 