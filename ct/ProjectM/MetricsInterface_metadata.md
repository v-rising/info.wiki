Type: Epic.OnlineServices.Metrics.MetricsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: BeginplayersessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: EndplayersessionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: BeginPlayerSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02F03390
		Ram Offset 0x182f04590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptions
			Default Value: 
	Method: EndPlayerSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02F03440
		Ram Offset 0x182f04640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptions
			Default Value: 