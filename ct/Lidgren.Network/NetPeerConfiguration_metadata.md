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
		File Offset 0x050BEE50
		Ram Offset 0x1850c0050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: appIdentifier
			Type: System.String
			Default Value: 
	Method: Lock:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00D41590
		Ram Offset 0x180d42790
		Virtual Method Slot: 65535

	Method: get_AppIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: DisableMessageType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BEE10
		Ram Offset 0x1850c0010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
	Method: SetMessageTypeEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BEE30
		Ram Offset 0x1850c0030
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
		File Offset 0x050BEE20
		Ram Offset 0x1850c0020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
	Method: get_UnreliableSizeBehaviour:
		Accessibility: Public
		Return Type: Lidgren.Network.NetUnreliableSizeBehaviour
		File Offset 0x00C81F80
		Ram Offset 0x180c83180
		Virtual Method Slot: 65535

	Method: set_UnreliableSizeBehaviour:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81FA0
		Ram Offset 0x180c831a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Lidgren.Network.NetUnreliableSizeBehaviour
			Default Value: 
	Method: get_NetworkThreadName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_NetworkThreadName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BF1A0
		Ram Offset 0x1850c03a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_MaximumConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94940
		Ram Offset 0x180c95b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_MaximumTransmissionUnit:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C829C0
		Ram Offset 0x180c83bc0
		Virtual Method Slot: 65535

	Method: get_UseMessageRecycling:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76AF0
		Ram Offset 0x180c77cf0
		Virtual Method Slot: 65535

	Method: get_RecycledCacheMaxCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76AC0
		Ram Offset 0x180c77cc0
		Virtual Method Slot: 65535

	Method: set_RecycledCacheMaxCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BF280
		Ram Offset 0x1850c0480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: set_ConnectionTimeout:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BF050
		Ram Offset 0x1850c0250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_SuppressUnreliableUnorderedAcks:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x010F51B0
		Ram Offset 0x1810f63b0
		Virtual Method Slot: 65535

	Method: get_LocalAddress:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_LocalAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BF0C0
		Ram Offset 0x1850c02c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Net.IPAddress
			Default Value: 
	Method: get_DualStack:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 65535

	Method: get_Port:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01221F30
		Ram Offset 0x181223130
		Virtual Method Slot: 65535

	Method: set_Port:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BF210
		Ram Offset 0x1850c0410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_ReceiveBufferSize:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C82C30
		Ram Offset 0x180c83e30
		Virtual Method Slot: 65535

	Method: get_SendBufferSize:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C82C40
		Ram Offset 0x180c83e40
		Virtual Method Slot: 65535

	Method: set_SendBufferSize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BF2F0
		Ram Offset 0x1850c04f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AcceptIncomingConnections:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E61270
		Ram Offset 0x180e62470
		Virtual Method Slot: 65535

	Method: set_AcceptIncomingConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01147970
		Ram Offset 0x181148b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_ResendHandshakeInterval:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013DCF40
		Ram Offset 0x1813de140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: set_MaximumHandshakeAttempts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050BF130
		Ram Offset 0x1850c0330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_AutoExpandMTU:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02671A50
		Ram Offset 0x182672c50
		Virtual Method Slot: 65535

	Method: get_ExpandMTUFrequency:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C6E310
		Ram Offset 0x183c6f510
		Virtual Method Slot: 65535

	Method: get_ExpandMTUFailAttempts:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01182DB0
		Ram Offset 0x181183fb0
		Virtual Method Slot: 65535
