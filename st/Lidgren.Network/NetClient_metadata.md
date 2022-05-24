Type: Lidgren.Network.NetClient:
	Base Class: 
		Lidgren.Network.NetPeer

	Interfaces:

	Method: get_ServerConnection:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x03982C90
		Ram Offset 0x183983890
		Virtual Method Slot: 65535

	Method: get_ConnectionStatus:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnectionStatus
		File Offset 0x03982C60
		Ram Offset 0x183983860
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03982C30
		Ram Offset 0x183983830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: Lidgren.Network.NetPeerConfiguration
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x039824D0
		Ram Offset 0x1839830d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: remoteEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 1:
			Name: hailMessage
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03982790
		Ram Offset 0x183983390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: byeMessage
			Type: System.String
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x03982AE0
		Ram Offset 0x1839836e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03982BB0
		Ram Offset 0x1839837b0
		Virtual Method Slot: 3
