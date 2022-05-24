Type: Lidgren.Network.NetOutgoingMessage:
	Base Class: 
		Lidgren.Network.NetBuffer

	Interfaces:

	Field: m_messageType
		Type: Lidgren.Network.NetMessageType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_isSent
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: m_recyclingCount
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_fragmentGroup
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_fragmentGroupTotalBits
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: m_fragmentChunkByteSize
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_fragmentChunkNumber
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03988940
		Ram Offset 0x183989540
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03988600
		Ram Offset 0x183989200
		Virtual Method Slot: 65535

	Method: Encode:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x039882F0
		Ram Offset 0x183988ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: intoBuffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: sequenceNumber
			Type: System.Int32
			Default Value: 
	Method: GetEncodedSize:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x039885B0
		Ram Offset 0x1839891b0
		Virtual Method Slot: 65535

	Method: Encrypt:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03988580
		Ram Offset 0x183989180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: encryption
			Type: Lidgren.Network.NetEncryption
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03988610
		Ram Offset 0x183989210
		Virtual Method Slot: 3
