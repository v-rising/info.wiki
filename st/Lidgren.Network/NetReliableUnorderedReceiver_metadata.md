Type: Lidgren.Network.NetReliableUnorderedReceiver:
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

	Field: m_earlyReceived
		Type: Lidgren.Network.NetBitVector
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04580000
		Ram Offset 0x184580c00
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
		File Offset 0x0457FD80
		Ram Offset 0x184580980
		Virtual Method Slot: 65535

	Method: ReceiveMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0457FDD0
		Ram Offset 0x1845809d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 