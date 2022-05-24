Type: Lidgren.Network.NetReceiverChannelBase:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_peer
		Type: Lidgren.Network.NetPeer
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_connection
		Type: Lidgren.Network.NetConnection
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050C8160
		Ram Offset 0x1850c9360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: Lidgren.Network.NetConnection
			Default Value: 
	Method: ReceiveMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 