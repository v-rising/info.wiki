Type: Lidgren.Network.NetUnreliableUnorderedReceiver:
	Base Class: 
		Lidgren.Network.NetReceiverChannelBase

	Interfaces:

	Field: m_doFlowControl
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04581290
		Ram Offset 0x184581e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: Lidgren.Network.NetConnection
			Default Value: 
	Method: ReceiveMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04581230
		Ram Offset 0x184581e30
		Virtual Method Slot: 4

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 