Type: StunMetrics.Reporting.ReportSnapshotDelegate:
	Base Class: 
		System.MulticastDelegate

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC7C70
		Ram Offset 0x180cc8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: object
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: method
			Type: System.IntPtr
			Default Value: 
	Method: Invoke:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F0F090
		Ram Offset 0x183f10290
		Virtual Method Slot: 13

		Parameter 0:
			Name: listenerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x03F44BD0
		Ram Offset 0x183f45dd0
		Virtual Method Slot: 14

		Parameter 0:
			Name: listenerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
		Parameter 2:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 3:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC7880
		Ram Offset 0x180cc8a80
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 