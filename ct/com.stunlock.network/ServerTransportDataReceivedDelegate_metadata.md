Type: Stunlock.Network.ServerTransportDataReceivedDelegate:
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
		File Offset 0x01CE7240
		Ram Offset 0x181ce8440
		Virtual Method Slot: 13

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x05E57140
		Ram Offset 0x185e58340
		Virtual Method Slot: 14

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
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
		File Offset 0x013A4B60
		Ram Offset 0x1813a5d60
		Virtual Method Slot: 15

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 