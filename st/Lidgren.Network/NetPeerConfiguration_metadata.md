Type: Lidgren.Network.NetPeerConfiguration:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: kDefaultMTU
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1408

	Static Field: c_isLockedMessage
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: You may not modify the NetPeerConfiguration after it has been used to initialize a NetPeer

	Field: m_isLocked
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_appIdentifier
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_networkThreadName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_localAddress
		Type: System.Net.IPAddress
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_broadcastAddress
		Type: System.Net.IPAddress
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_dualStack
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_acceptIncomingConnections
		Type: System.Boolean
		Offset in Defining Type: 0x39
		Has Default: False

	Field: m_maximumConnections
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: m_defaultOutgoingMessageCapacity
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_pingInterval
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: m_useMessageRecycling
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_recycledCacheMaxCount
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: m_connectionTimeout
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_enableUPnP
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: m_autoFlushSendQueue
		Type: System.Boolean
		Offset in Defining Type: 0x55
		Has Default: False

	Field: m_unreliableSizeBehaviour
		Type: Lidgren.Network.NetUnreliableSizeBehaviour
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_suppressUnreliableUnorderedAcks
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: m_disabledTypes
		Type: Lidgren.Network.NetIncomingMessageType
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_port
		Type: System.Int32
		Offset in Defining Type: 0x64
		Has Default: False

	Field: m_receiveBufferSize
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: m_sendBufferSize
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: m_resendHandshakeInterval
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: m_maximumHandshakeAttempts
		Type: System.Int32
		Offset in Defining Type: 0x74
		Has Default: False

	Field: m_loss
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: m_duplicates
		Type: System.Single
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: m_minimumOneWayLatency
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: m_randomOneWayLatency
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Field: m_maximumTransmissionUnit
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: m_autoExpandMTU
		Type: System.Boolean
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: m_expandMTUFrequency
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: m_expandMTUFailAttempts
		Type: System.Int32
		Offset in Defining Type: 0x94
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039889E0
		Ram Offset 0x1839895e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: appIdentifier
			Type: System.String
			Default Value: 
	Method: Lock:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01A86CF0
		Ram Offset 0x181a878f0
		Virtual Method Slot: 65535

	Method: get_AppIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: DisableMessageType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039889A0
		Ram Offset 0x1839895a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
	Method: SetMessageTypeEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039889C0
		Ram Offset 0x1839895c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
		Parameter 1:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: IsMessageTypeEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039889B0
		Ram Offset 0x1839895b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
	Method: get_UnreliableSizeBehaviour:
		Accessibility: Public
		Return Type: Lidgren.Network.NetUnreliableSizeBehaviour
		File Offset 0x007C9630
		Ram Offset 0x1807ca230
		Virtual Method Slot: 65535

	Method: set_UnreliableSizeBehaviour:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0F090
		Ram Offset 0x180e0fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Lidgren.Network.NetUnreliableSizeBehaviour
			Default Value: 
	Method: get_NetworkThreadName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_NetworkThreadName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03988D40
		Ram Offset 0x183989940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_MaximumConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A9340
		Ram Offset 0x1818a9f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_MaximumTransmissionUnit:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x007CFF30
		Ram Offset 0x1807d0b30
		Virtual Method Slot: 65535

	Method: get_UseMessageRecycling:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0082E730
		Ram Offset 0x18082f330
		Virtual Method Slot: 65535

	Method: get_RecycledCacheMaxCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DE2C60
		Ram Offset 0x180de3860
		Virtual Method Slot: 65535

	Method: set_RecycledCacheMaxCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03988E20
		Ram Offset 0x183989a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: set_ConnectionTimeout:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03988BF0
		Ram Offset 0x1839897f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_SuppressUnreliableUnorderedAcks:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01546790
		Ram Offset 0x181547390
		Virtual Method Slot: 65535

	Method: get_LocalAddress:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_LocalAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03988C60
		Ram Offset 0x183989860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Net.IPAddress
			Default Value: 
	Method: get_DualStack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF30
		Ram Offset 0x1808bdb30
		Virtual Method Slot: 65535

	Method: get_Port:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00B19BB0
		Ram Offset 0x180b1a7b0
		Virtual Method Slot: 65535

	Method: set_Port:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03988DB0
		Ram Offset 0x1839899b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_ReceiveBufferSize:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x019EF5B0
		Ram Offset 0x1819f01b0
		Virtual Method Slot: 65535

	Method: get_SendBufferSize:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00E0E280
		Ram Offset 0x180e0ee80
		Virtual Method Slot: 65535

	Method: set_SendBufferSize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03988E90
		Ram Offset 0x183989a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AcceptIncomingConnections:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF40
		Ram Offset 0x1808bdb40
		Virtual Method Slot: 65535

	Method: set_AcceptIncomingConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008BCF70
		Ram Offset 0x1808bdb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_ResendHandshakeInterval:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E0EDC0
		Ram Offset 0x180e0f9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: set_MaximumHandshakeAttempts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03988CD0
		Ram Offset 0x1839898d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AutoExpandMTU:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03988BE0
		Ram Offset 0x1839897e0
		Virtual Method Slot: 65535

	Method: get_ExpandMTUFrequency:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x020A5C30
		Ram Offset 0x1820a6830
		Virtual Method Slot: 65535

	Method: get_ExpandMTUFailAttempts:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0285AD10
		Ram Offset 0x18285b910
		Virtual Method Slot: 65535
