Type: StunMetrics.Metric:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _Registry
		Type: StunMetrics.Core.MetricRegistry
		Offset in Defining Type: 0x2D84A0
		Has Default: False

	Method: get_Registry:
		Accessibility: Public
		Return Type: StunMetrics.Core.MetricRegistry
		File Offset 0x02599830
		Ram Offset 0x18259a430
		Virtual Method Slot: 65535

	Method: get_BaseContext:
		Accessibility: Public
		Return Type: StunMetrics.MetricContext
		File Offset 0x02599760
		Ram Offset 0x18259a360
		Virtual Method Slot: 65535

	Method: get_Reports:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.ReportingAPI
		File Offset 0x02599890
		Ram Offset 0x18259a490
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025995A0
		Ram Offset 0x18259a1a0
		Virtual Method Slot: 65535

	Method: SetRegistry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02598DE0
		Ram Offset 0x1825999e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02598CE0
		Ram Offset 0x1825998e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: StunMetrics.MetricConfig
			Default Value: 
	Method: UnhashName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02599430
		Ram Offset 0x18259a030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.Int32
			Default Value: 
	Method: Gauge:
		Accessibility: Public
		Return Type: StunMetrics.GaugeAPI
		File Offset 0x02598790
		Ram Offset 0x182599390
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
		File Offset 0x02598420
		Ram Offset 0x182599020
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
		File Offset 0x02598F50
		Ram Offset 0x182599b50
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
		File Offset 0x02599050
		Ram Offset 0x182599c50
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
		File Offset 0x02598860
		Ram Offset 0x182599460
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
		File Offset 0x02598950
		Ram Offset 0x182599550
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