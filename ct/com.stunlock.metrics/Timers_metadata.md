Type: StunMetrics.Metrics.Timers:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunMetrics.Metrics.Timers/DisposeTimerDelegate

	Field: _Registry
		Type: StunMetrics.Core.MetricRegistry
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _TimerContextDisposed
		Type: StunMetrics.Metrics.Timers/DisposeTimerDelegate
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F4B9D0
		Ram Offset 0x183f4cbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registry
			Type: StunMetrics.Core.MetricRegistry
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Assembly
		Return Type: StunMetrics.DataId
		File Offset 0x03F4B5A0
		Ram Offset 0x183f4c7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 
	Method: TimerContextDisposed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F4B880
		Ram Offset 0x183f4ca80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: duration
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: unit
			Type: StunMetrics.TimeUnit
			Default Value: 
	Method: Record:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F4B750
		Ram Offset 0x183f4c950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: duration
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: unit
			Type: StunMetrics.TimeUnit
			Default Value: 