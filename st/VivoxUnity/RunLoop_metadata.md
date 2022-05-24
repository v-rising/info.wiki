Type: RunLoop:
	Base Class: 
		System.MulticastDelegate

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x002EDD50
		Ram Offset 0x1802ee950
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
		File Offset 0x01971F50
		Ram Offset 0x181972b50
		Virtual Method Slot: 13

		Parameter 0:
			Name: didWork
			Type: System.Boolean
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x01971EC0
		Ram Offset 0x181972ac0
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
		File Offset 0x006162A0
		Ram Offset 0x180616ea0
		Virtual Method Slot: 15

		Parameter 0:
			Name: didWork
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 