Type: Lidgren.Network.NetPeer:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: HostByte
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: s_initializedPeersCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ClientByte
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Field: m_lastUsedFragmentGroup
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_receivedFragmentGroups
		Type: System.Collections.Generic.Dictionary`2<Lidgren.Network.NetConnection,System.Collections.Generic.Dictionary`2<System.Int32,Lidgren.Network.ReceivedFragmentGroup>>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_status
		Type: Lidgren.Network.NetPeerStatus
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_networkThread
		Type: System.Threading.Thread
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_socket
		Type: System.Net.Sockets.Socket
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_sendBuffer
		Type: System.Byte[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_receiveBuffer
		Type: System.Byte[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_readHelperMessage
		Type: Lidgren.Network.NetIncomingMessage
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_senderRemote
		Type: System.Net.EndPoint
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_initializeLock
		Type: System.Object
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_frameCounter
		Type: System.UInt32
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_lastHeartbeat
		Type: System.Double
		Offset in Defining Type: 0x68
		Has Default: False

	Field: m_lastSocketBind
		Type: System.Double
		Offset in Defining Type: 0x70
		Has Default: False

	Field: m_upnp
		Type: Lidgren.Network.NetUPnP
		Offset in Defining Type: 0x78
		Has Default: False

	Field: m_needFlushSendQueue
		Type: System.Boolean
		Offset in Defining Type: 0x80
		Has Default: False

	Field: m_configuration
		Type: Lidgren.Network.NetPeerConfiguration
		Offset in Defining Type: 0x88
		Has Default: False

	Field: m_releasedIncomingMessages
		Type: Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: m_unsentUnconnectedMessages
		Type: Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: m_handshakes
		Type: System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: m_statistics
		Type: Lidgren.Network.NetPeerStatistics
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: m_uniqueIdentifier
		Type: System.Int64
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: m_executeFlushSendQueue
		Type: System.Boolean
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: m_messageReceivedEvent
		Type: System.Threading.AutoResetEvent
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: m_receiveCallbacks
		Type: System.Collections.Generic.List`1<Lidgren.Network.NetTuple`2<System.Threading.SynchronizationContext,System.Threading.SendOrPostCallback>>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: m_storagePool
		Type: System.Collections.Generic.List`1<System.Byte[]>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: m_outgoingMessagesPool
		Type: Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: m_incomingMessagesPool
		Type: Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: m_storagePoolBytes
		Type: System.Int32
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: m_storageSlotsUsedCount
		Type: System.Int32
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: m_maxCacheCount
		Type: System.Int32
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: m_listenPort
		Type: System.Int32
		Offset in Defining Type: 0xF4
		Has Default: False

	Field: m_tag
		Type: System.Object
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: m_messageReceivedEventCreationLock
		Type: System.Object
		Offset in Defining Type: 0x100
		Has Default: False

	Field: m_connections
		Type: System.Collections.Generic.List`1<Lidgren.Network.NetConnection>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: m_connectionLookup
		Type: System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: m_shutdownReason
		Type: System.String
		Offset in Defining Type: 0x118
		Has Default: False

	Method: HandleNatIntroduction:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398BDE0
		Ram Offset 0x18398c9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Int32
			Default Value: 
	Method: HandleNatPunch:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398C290
		Ram Offset 0x18398ce90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: senderEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: HandleNatPunchConfirmRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398C040
		Ram Offset 0x18398cc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: senderEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: HandleNatPunchConfirmed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398C1B0
		Ram Offset 0x18398cdb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: senderEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: DiscoverLocalPeers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0398ADC0
		Ram Offset 0x18398b9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverPort
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: um
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: DiscoverKnownPeer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0398AC40
		Ram Offset 0x18398b840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ipAddress
			Type: System.Net.IPAddress
			Default Value: 
		Parameter 1:
			Name: serverPort
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: om
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: DiscoverKnownPeer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0398AB20
		Ram Offset 0x18398b720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endPoint
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 1:
			Name: om
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: SendFragmentedMessage:
		Accessibility: Private
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x0398FB20
		Ram Offset 0x183990720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: recipients
			Type: System.Collections.Generic.IList`1<Lidgren.Network.NetConnection>
			Default Value: 
		Parameter 2:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
		Parameter 3:
			Name: sequenceChannel
			Type: System.Int32
			Default Value: 
	Method: HandleReleasedFragment:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398C460
		Ram Offset 0x18398d060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: im
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: get_Socket:
		Accessibility: Public
		Return Type: System.Net.Sockets.Socket
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: ReleaseMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398F8D0
		Ram Offset 0x1839904d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: BindSocket:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03989D20
		Ram Offset 0x18398a920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reBind
			Type: System.Boolean
			Default Value: 
	Method: InitializeNetwork:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398D1F0
		Ram Offset 0x18398ddf0
		Virtual Method Slot: 65535

	Method: NetworkLoop:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398DA00
		Ram Offset 0x18398e600
		Virtual Method Slot: 65535

	Method: ExecutePeerShutdown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398AF60
		Ram Offset 0x18398bb60
		Virtual Method Slot: 65535

	Method: Heartbeat:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398CB10
		Ram Offset 0x18398d710
		Virtual Method Slot: 65535

	Method: ReceiveSocketData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398DD80
		Ram Offset 0x18398e980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: FlushSendQueue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0398B7B0
		Ram Offset 0x18398c3b0
		Virtual Method Slot: 65535

	Method: HandleIncomingDiscoveryRequest:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398BC20
		Ram Offset 0x18398c820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: senderEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 2:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: payloadByteLength
			Type: System.Int32
			Default Value: 
	Method: HandleIncomingDiscoveryResponse:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398BD00
		Ram Offset 0x18398c900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: senderEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 2:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: payloadByteLength
			Type: System.Int32
			Default Value: 
	Method: ReceivedUnconnectedLibraryMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398E880
		Ram Offset 0x18398f480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: senderEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 2:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
		Parameter 3:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: payloadByteLength
			Type: System.Int32
			Default Value: 
	Method: AcceptConnection:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03989A80
		Ram Offset 0x18398a680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conn
			Type: Lidgren.Network.NetConnection
			Default Value: 
	Method: SetupReadHelperMessage:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetIncomingMessage
		File Offset 0x03990FC0
		Ram Offset 0x183991bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: payloadLength
			Type: System.Int32
			Default Value: 
	Method: SendMTUPacket:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x039900E0
		Ram Offset 0x183990ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numBytes
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: SendPacket:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039909C0
		Ram Offset 0x1839915c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numBytes
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 2:
			Name: numMessages
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: connectionReset
			Type: System.Boolean
			Default Value: 
	Method: FlushDelayedPackets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: LogWarning:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398D9B0
		Ram Offset 0x18398e5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: LogError:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398D960
		Ram Offset 0x18398e560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: InitializePools:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0398D7C0
		Ram Offset 0x18398e3c0
		Virtual Method Slot: 65535

	Method: GetStorage:
		Accessibility: Assembly
		Return Type: System.Byte[]
		File Offset 0x0398B9F0
		Ram Offset 0x18398c5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minimumCapacityInBytes
			Type: System.Int32
			Default Value: 
	Method: Recycle:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398F3E0
		Ram Offset 0x18398ffe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: storage
			Type: System.Byte[]
			Default Value: 
	Method: CreateMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetOutgoingMessage
		File Offset 0x0398AAB0
		Ram Offset 0x18398b6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: content
			Type: System.String
			Default Value: 
	Method: CreateMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetOutgoingMessage
		File Offset 0x0398A9A0
		Ram Offset 0x18398b5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initialCapacity
			Type: System.Int32
			Default Value: 
	Method: CreateIncomingMessage:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetIncomingMessage
		File Offset 0x0398A760
		Ram Offset 0x18398b360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
		Parameter 1:
			Name: useStorageData
			Type: System.Byte[]
			Default Value: 
	Method: CreateIncomingMessage:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetIncomingMessage
		File Offset 0x0398A870
		Ram Offset 0x18398b470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
		Parameter 1:
			Name: minimumByteSize
			Type: System.Int32
			Default Value: 
	Method: Recycle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0398F7E0
		Ram Offset 0x1839903e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: Recycle:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398F6F0
		Ram Offset 0x1839902f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: CreateIncomingMessage:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetIncomingMessage
		File Offset 0x0398A670
		Ram Offset 0x18398b270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetIncomingMessageType
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x039909A0
		Ram Offset 0x1839915a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: recipient
			Type: Lidgren.Network.NetConnection
			Default Value: 
		Parameter 2:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x03990700
		Ram Offset 0x183991300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: recipient
			Type: Lidgren.Network.NetConnection
			Default Value: 
		Parameter 2:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
		Parameter 3:
			Name: sequenceChannel
			Type: System.Int32
			Default Value: 
	Method: GetMTU:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x0398B7C0
		Ram Offset 0x18398c3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: recipients
			Type: System.Collections.Generic.IList`1<Lidgren.Network.NetConnection>
			Default Value: 
	Method: get_Status:
		Accessibility: Public
		Return Type: Lidgren.Network.NetPeerStatus
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_ConnectionsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x039916A0
		Ram Offset 0x1839922a0
		Virtual Method Slot: 65535

	Method: get_Statistics:
		Accessibility: Public
		Return Type: Lidgren.Network.NetPeerStatistics
		File Offset 0x006138F0
		Ram Offset 0x1806144f0
		Virtual Method Slot: 65535

	Method: get_Configuration:
		Accessibility: Public
		Return Type: Lidgren.Network.NetPeerConfiguration
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039912F0
		Ram Offset 0x183991ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: Lidgren.Network.NetPeerConfiguration
			Default Value: 
	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03991030
		Ram Offset 0x183991c30
		Virtual Method Slot: 65535

	Method: ReadMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetIncomingMessage
		File Offset 0x0398DB00
		Ram Offset 0x18398e700
		Virtual Method Slot: 65535

	Method: ReadMessages:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0398DBA0
		Ram Offset 0x18398e7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: addTo
			Type: System.Collections.Generic.IList`1<Lidgren.Network.NetIncomingMessage>
			Default Value: 
	Method: SendLibrary:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03990050
		Ram Offset 0x183990c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: recipient
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: GetNetEndPoint:
		Accessibility: Private
		Return Type: System.Net.IPEndPoint
		File Offset 0x0398B900
		Ram Offset 0x18398c500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: host
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.Int32
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x0398A560
		Ram Offset 0x18398b160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: host
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.Int32
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnection
		File Offset 0x0398A130
		Ram Offset 0x18398ad30
		Virtual Method Slot: 4

		Parameter 0:
			Name: remoteEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 1:
			Name: hailMessage
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: RawSend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0398DA90
		Ram Offset 0x18398e690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arr
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: destination
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: ThrowOrLog:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0398D960
		Ram Offset 0x18398e560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03991000
		Ram Offset 0x183991c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bye
			Type: System.String
			Default Value: 