Type: Stunlock.Network.ServerTransportUserDisconnectedDelegate:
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
		File Offset 0x05E57270
		Ram Offset 0x185e58470
		Virtual Method Slot: 13

		Parameter 0:
			Name: changeReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 2:
			Name: extraData
			Type: System.String
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x05E571D0
		Ram Offset 0x185e583d0
		Virtual Method Slot: 14

		Parameter 0:
			Name: changeReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 2:
			Name: extraData
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 4:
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