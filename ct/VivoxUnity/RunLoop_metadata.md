Type: RunLoop:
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
		File Offset 0x00E140F0
		Ram Offset 0x180e152f0
		Virtual Method Slot: 13

		Parameter 0:
			Name: didWork
			Type: System.Boolean
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x034932F0
		Ram Offset 0x1834944f0
		Virtual Method Slot: 14

		Parameter 0:
			Name: didWork
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 2:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013A4B60
		Ram Offset 0x1813a5d60
		Virtual Method Slot: 15

		Parameter 0:
			Name: didWork
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 