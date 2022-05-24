Type: Lidgren.Network.NetUnreliableSenderChannel:
	Base Class: 
		Lidgren.Network.NetSenderChannelBase

	Interfaces:

	Field: m_connection
		Type: Lidgren.Network.NetConnection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_windowStart
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_windowSize
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_sendStart
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_doFlowControl
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: m_receivedAcks
		Type: Lidgren.Network.NetBitVector
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04580FF0
		Ram Offset 0x184581bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: Lidgren.Network.NetConnection
			Default Value: 
		Parameter 1:
			Name: windowSize
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
	Method: GetAllowedSends:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x04580D40
		Ram Offset 0x184581940
		Virtual Method Slot: 4

	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04580ED0
		Ram Offset 0x184581ad0
		Virtual Method Slot: 8

	Method: Enqueue:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x04580BB0
		Ram Offset 0x1845817b0
		Virtual Method Slot: 6

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: SendQueuedMessages:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04580F30
		Ram Offset 0x184581b30
		Virtual Method Slot: 7

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: ExecuteSend:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04580CC0
		Ram Offset 0x1845818c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: ReceiveAcknowledge:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04580D70
		Ram Offset 0x184581970
		Virtual Method Slot: 9

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: seqNr
			Type: System.Int32
			Default Value: 