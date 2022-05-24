Type: StunMetrics.Metric:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _Registry
		Type: StunMetrics.Core.MetricRegistry
		Offset in Defining Type: 0x826B0
		Has Default: False

	Method: get_Registry:
		Accessibility: Public
		Return Type: StunMetrics.Core.MetricRegistry
		File Offset 0x03F42E90
		Ram Offset 0x183f44090
		Virtual Method Slot: 65535

	Method: get_BaseContext:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x03F42DC0
		Ram Offset 0x183f43fc0
		Virtual Method Slot: 65535

	Method: get_Reports:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.ReportingAPI
		File Offset 0x03F42EF0
		Ram Offset 0x183f440f0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F42C00
		Ram Offset 0x183f43e00
		Virtual Method Slot: 65535

	Method: SetRegistry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F42440
		Ram Offset 0x183f43640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F42340
		Ram Offset 0x183f43540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: UnhashName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03F42A90
		Ram Offset 0x183f43c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.Int32
			Default Value: 
	Method: Gauge:
		Accessibility: Public
		Return Type: StunMetrics.GaugeAPI
		File Offset 0x03F41DF0
		Ram Offset 0x183f42ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: unit
			Type: StunMetrics.Unit
			Default Value: 
		Parameter 2:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 
	Method: Gauge:
		Accessibility: Public
		Return Type: StunMetrics.GaugeAPI
		File Offset 0x03F41A80
		Ram Offset 0x183f42c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: StunMetrics.ContextId
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: unit
			Type: StunMetrics.Unit
			Default Value: 
		Parameter 3:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 
	Method: Timer:
		Accessibility: Public
		Return Type: StunMetrics.TimerAPI
		File Offset 0x03F425B0
		Ram Offset 0x183f437b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: unit
			Type: StunMetrics.Unit
			Default Value: 
		Parameter 2:
			Name: rateUnit
			Type: StunMetrics.TimeUnit
			Default Value: 3
		Parameter 3:
			Name: durationUnit
			Type: StunMetrics.TimeUnit
			Default Value: 2
		Parameter 4:
			Name: samplingType
			Type: StunMetrics.SamplingType
			Default Value: 2
		Parameter 5:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: False
		Parameter 6:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 
	Method: Timer:
		Accessibility: Public
		Return Type: StunMetrics.TimerAPI
		File Offset 0x03F426B0
		Ram Offset 0x183f438b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: StunMetrics.ContextId
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: unit
			Type: StunMetrics.Unit
			Default Value: 
		Parameter 3:
			Name: rateUnit
			Type: StunMetrics.TimeUnit
			Default Value: 3
		Parameter 4:
			Name: durationUnit
			Type: StunMetrics.TimeUnit
			Default Value: 2
		Parameter 5:
			Name: samplingType
			Type: StunMetrics.SamplingType
			Default Value: 2
		Parameter 6:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 
	Method: Histogram:
		Accessibility: Public
		Return Type: StunMetrics.HistogramAPI
		File Offset 0x03F41EC0
		Ram Offset 0x183f430c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: unit
			Type: StunMetrics.Unit
			Default Value: 
		Parameter 2:
			Name: samplingType
			Type: StunMetrics.SamplingType
			Default Value: 2
		Parameter 3:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: False
		Parameter 4:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 
	Method: Histogram:
		Accessibility: Public
		Return Type: StunMetrics.HistogramAPI
		File Offset 0x03F41FB0
		Ram Offset 0x183f431b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: StunMetrics.ContextId
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: unit
			Type: StunMetrics.Unit
			Default Value: 
		Parameter 3:
			Name: samplingType
			Type: StunMetrics.SamplingType
			Default Value: 2
		Parameter 4:
			Name: reverseValuePriority
			Type: System.Boolean
			Default Value: False
		Parameter 5:
			Name: tags
			Type: StunMetrics.MetricTags
			Default Value: 