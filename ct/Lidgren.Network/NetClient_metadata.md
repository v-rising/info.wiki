Type: Lidgren.Network.NetClient:
	Base Class: 
		Lidgren.Network.NetPeer

	Interfaces:

	Method: get_ServerConnection:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x050B9100
		Ram Offset 0x1850ba300
		Virtual Method Slot: 65535

	Method: get_ConnectionStatus:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnectionStatus
		File Offset 0x050B90D0
		Ram Offset 0x1850ba2d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050B90A0
		Ram Offset 0x1850ba2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: Lidgren.Network.NetPeerConfiguration
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x050B8940
		Ram Offset 0x1850b9b40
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
		File Offset 0x050B8C00
		Ram Offset 0x1850b9e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: byeMessage
			Type: System.String
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x050B8F50
		Ram Offset 0x1850ba150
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
		File Offset 0x050B9020
		Ram Offset 0x1850ba220
		Virtual Method Slot: 3
