Type: StunMetrics.Core.MetricRegistry:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Destroyed
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DataPool
		Type: StunMetrics.Core.MetricPool
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Config
		Type: StunMetrics.MetricConfig
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Contexts
		Type: StunMetrics.Metrics.Contexts
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Gauges
		Type: StunMetrics.Metrics.Gauges
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Meters
		Type: StunMetrics.Metrics.Meters
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Counters
		Type: StunMetrics.Metrics.Counters
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Histograms
		Type: StunMetrics.Metrics.Histograms
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Timers
		Type: StunMetrics.Metrics.Timers
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Reports
		Type: StunMetrics.Reporting.ReportingAPI
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: get_Enabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F40830
		Ram Offset 0x183f41a30
		Virtual Method Slot: 65535

	Method: get_BaseContext:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x03F407B0
		Ram Offset 0x183f419b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F403E0
		Ram Offset 0x183f415e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F402C0
		Ram Offset 0x183f414c0
		Virtual Method Slot: 65535
