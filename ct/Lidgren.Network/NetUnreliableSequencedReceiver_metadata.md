Type: Lidgren.Network.NetUnreliableSequencedReceiver:
	Base Class: 
		Lidgren.Network.NetReceiverChannelBase

	Interfaces:

	Field: m_lastReceivedSequenceNumber
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E9B9B0
		Ram Offset 0x185e9cbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: Lidgren.Network.NetConnection
			Default Value: 
	Method: ReceiveMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05E9B8B0
		Ram Offset 0x185e9cab0
		Virtual Method Slot: 4

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 