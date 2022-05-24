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
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_DeliveryMethod:
		Accessibility: Public
		Return Type: Lidgren.Network.NetDeliveryMethod
		File Offset 0x050BE6A0
		Ram Offset 0x1850bf8a0
		Virtual Method Slot: 65535

	Method: get_SequenceChannel:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x050BE700
		Ram Offset 0x1850bf900
		Virtual Method Slot: 65535

	Method: get_SenderEndPoint:
		Accessibility: Public
		Return Type: System.Net.IPEndPoint
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: get_SenderConnection:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: get_ReceiveTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x00D995A0
		Ram Offset 0x180d9a7a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BE630
		Ram Offset 0x1850bf830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BE350
		Ram Offset 0x1850bf550
		Virtual Method Slot: 65535

	Method: Decrypt:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0118CE90
		Ram Offset 0x18118e090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: encryption
			Type: Lidgren.Network.NetEncryption
			Default Value: 
	Method: ReadTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x050BE2D0
		Ram Offset 0x1850bf4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: highPrecision
			Type: System.Boolean
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x050BE390
		Ram Offset 0x1850bf590
		Virtual Method Slot: 3
