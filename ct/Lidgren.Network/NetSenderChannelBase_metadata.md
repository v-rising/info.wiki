Type: Lidgren.Network.NetSenderChannelBase:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_queuedSends
		Type: Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: GetAllowedSends:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: get_QueuedSendsCount:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x05E9A860
		Ram Offset 0x185e9ba60
		Virtual Method Slot: 65535

	Method: NeedToSendMessages:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x05E9A810
		Ram Offset 0x185e9ba10
		Virtual Method Slot: 5

	Method: Enqueue:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: SendQueuedMessages:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

	Method: ReceiveAcknowledge:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: sequenceNumber
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
