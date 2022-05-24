Type: Lidgren.Network.NetConnectionStatistics:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_connection
		Type: Lidgren.Network.NetConnection
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_sentPackets
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_receivedPackets
		Type: System.Int64
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_sentMessages
		Type: System.Int64
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_receivedMessages
		Type: System.Int64
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_droppedMessages
		Type: System.Int64
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_receivedFragments
		Type: System.Int64
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_sentBytes
		Type: System.Int64
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_receivedBytes
		Type: System.Int64
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_resentMessagesDueToDelay
		Type: System.Int64
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_resentMessagesDueToHole
		Type: System.Int64
		Offset in Defining Type: 0x60
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039838F0
		Ram Offset 0x1839844f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conn
			Type: Lidgren.Network.NetConnection
			Default Value: 
	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03982D80
		Ram Offset 0x183983980
		Virtual Method Slot: 65535

	Method: PacketSent:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03982D60
		Ram Offset 0x183983960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numBytes
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: numMessages
			Type: System.Int32
			Default Value: 
	Method: PacketReceived:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03982D40
		Ram Offset 0x183983940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numBytes
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: numMessages
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numFragments
			Type: System.Int32
			Default Value: 
	Method: MessageResent:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03982D30
		Ram Offset 0x183983930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: Lidgren.Network.MessageResendReason
			Default Value: 
	Method: MessageDropped:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03982D20
		Ram Offset 0x183983920
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03982DB0
		Ram Offset 0x1839839b0
		Virtual Method Slot: 3
