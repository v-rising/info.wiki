Type: Stunlock.Network.ClientTransportDataReceivedDelegate:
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
		File Offset 0x04509E80
		Ram Offset 0x18450aa80
		Virtual Method Slot: 13

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x0450B600
		Ram Offset 0x18450c200
		Virtual Method Slot: 14

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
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
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 