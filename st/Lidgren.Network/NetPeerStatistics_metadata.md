Type: Lidgren.Network.NetPeerStatistics:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_peer
		Type: Lidgren.Network.NetPeer
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_sentPackets
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_receivedPackets
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_sentMessages
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_receivedMessages
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_receivedFragments
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_sentBytes
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: m_receivedBytes
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_bytesAllocated
		Type: System.Int64
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03989A30
		Ram Offset 0x18398a630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: peer
			Type: Lidgren.Network.NetPeer
			Default Value: 
	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03988F20
		Ram Offset 0x183989b20
		Virtual Method Slot: 65535

	Method: get_SentPackets:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: get_ReceivedPackets:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535

	Method: get_SentBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD09D0
		Ram Offset 0x180bd15d0
		Virtual Method Slot: 65535

	Method: get_ReceivedBytes:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: PacketSent:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03988F10
		Ram Offset 0x183989b10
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
		File Offset 0x03988F00
		Ram Offset 0x183989b00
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
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03988F40
		Ram Offset 0x183989b40
		Virtual Method Slot: 3
