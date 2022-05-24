Type: Epic.OnlineServices.Reports.ReportsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: ReportcontextMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4096

	Static Field: ReportmessageMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 512

	Static Field: SendplayerbehaviorreportApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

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
	Method: SendPlayerBehaviorReport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A05ED0
		Ram Offset 0x184a06ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Reports.OnSendPlayerBehaviorReportCompleteCallback
			Default Value: 
	Method: OnSendPlayerBehaviorReportCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A05E30
		Ram Offset 0x184a06a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 