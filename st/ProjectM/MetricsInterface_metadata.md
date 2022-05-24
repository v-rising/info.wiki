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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: BeginPlayerSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C2E6E0
		Ram Offset 0x184c2f2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptions
			Default Value: 
	Method: EndPlayerSession:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04C2E790
		Ram Offset 0x184c2f390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptions
			Default Value: 