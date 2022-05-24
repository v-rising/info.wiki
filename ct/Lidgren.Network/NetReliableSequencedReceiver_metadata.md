Type: Lidgren.Network.NetReliableSequencedReceiver:
	Base Class: 
		Lidgren.Network.NetReceiverChannelBase

	Interfaces:

	Field: m_windowStart
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_windowSize
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E9A4E0
		Ram Offset 0x185e9b6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: Lidgren.Network.NetConnection
			Default Value: 
		Parameter 1:
			Name: windowSize
			Type: System.Int32
			Default Value: 
	Method: AdvanceWindow:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E9A390
		Ram Offset 0x185e9b590
		Virtual Method Slot: 65535

	Method: ReceiveMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05E9A3B0
		Ram Offset 0x185e9b5b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 