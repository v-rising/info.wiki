Type: Lidgren.Network.NetIncomingMessage:
	Base Class: 
		Lidgren.Network.NetBuffer

	Interfaces:

	Field: m_incomingMessageType
		Type: Lidgren.Network.NetIncomingMessageType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_senderEndPoint
		Type: System.Net.IPEndPoint
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_senderConnection
		Type: Lidgren.Network.NetConnection
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_sequenceNumber
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_receivedMessageType
		Type: Lidgren.Network.NetMessageType
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: m_isFragment
		Type: System.Boolean
		Offset in Defining Type: 0x3D
		Has Default: False

	Field: m_receiveTime
		Type: System.Double
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_MessageType:
		Accessibility: Public
		Return Type: Lidgren.Network.NetIncomingMessageType
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_DeliveryMethod:
		Accessibility: Public
		Return Type: Lidgren.Network.NetDeliveryMethod
		File Offset 0x03988230
		Ram Offset 0x183988e30
		Virtual Method Slot: 65535

	Method: get_SequenceChannel:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03988290
		Ram Offset 0x183988e90
		Virtual Method Slot: 65535

	Method: get_SenderEndPoint:
		Accessibility: Public
		Return Type: System.Net.IPEndPoint
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: get_SenderConnection:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: get_ReceiveTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x0224A0D0
		Ram Offset 0x18224acd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039881C0
		Ram Offset 0x183988dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03987EE0
		Ram Offset 0x183988ae0
		Virtual Method Slot: 65535

	Method: Decrypt:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x030C4F70
		Ram Offset 0x1830c5b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: encryption
			Type: Lidgren.Network.NetEncryption
			Default Value: 
	Method: ReadTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x03987E60
		Ram Offset 0x183988a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: highPrecision
			Type: System.Boolean
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03987F20
		Ram Offset 0x183988b20
		Virtual Method Slot: 3
