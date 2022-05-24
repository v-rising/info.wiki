Type: Lidgren.Network.NetReliableSenderChannel:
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

	Field: m_anyStoredResends
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: m_receivedAcks
		Type: Lidgren.Network.NetBitVector
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_storedMessages
		Type: Lidgren.Network.NetStoredReliableMessage[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_resendDelay
		Type: System.Double
		Offset in Defining Type: 0x40
		Has Default: False

	Method: NeedToSendMessages:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x050C8A70
		Ram Offset 0x1850c9c70
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050C91E0
		Ram Offset 0x1850ca3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: Lidgren.Network.NetConnection
			Default Value: 
		Parameter 1:
			Name: windowSize
			Type: System.Int32
			Default Value: 
	Method: GetAllowedSends:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x050C8A40
		Ram Offset 0x1850c9c40
		Virtual Method Slot: 4

	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050C8E90
		Ram Offset 0x1850ca090
		Virtual Method Slot: 8

	Method: Enqueue:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x050C8830
		Ram Offset 0x1850c9a30
		Virtual Method Slot: 6

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: SendQueuedMessages:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050C8F80
		Ram Offset 0x1850ca180
		Virtual Method Slot: 7

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: ExecuteSend:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050C88F0
		Ram Offset 0x1850c9af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: message
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: DestoreMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050C8720
		Ram Offset 0x1850c9920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: storeIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: resetTimeout
			Type: System.Boolean
			Default Value: 
	Method: ReceiveAcknowledge:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050C8A90
		Ram Offset 0x1850c9c90
		Virtual Method Slot: 9

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: seqNr
			Type: System.Int32
			Default Value: 