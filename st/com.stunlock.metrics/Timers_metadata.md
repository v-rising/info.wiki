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
		File Offset 0x025A2760
		Ram Offset 0x1825a3360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registry
			Type: StunMetrics.Core.MetricRegistry
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Assembly
		Return Type: StunMetrics.DataId
		File Offset 0x025A2330
		Ram Offset 0x1825a2f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: metricId
			Type: StunMetrics.Metrics.FullMetricId`1<StunMetrics.Metrics.TimerDefinition>
			Default Value: 
	Method: TimerContextDisposed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025A2610
		Ram Offset 0x1825a3210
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
		File Offset 0x025A24E0
		Ram Offset 0x1825a30e0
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