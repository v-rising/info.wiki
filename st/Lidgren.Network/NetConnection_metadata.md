Type: Lidgren.Network.NetConnection:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Lidgren.Network.NetConnection/ExpandMTUStatus

	Static Field: m_infrequentEventsSkipFrames
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: c_protocolMaxMTU
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8190

	Static Field: m_messageCoalesceFrames
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: m_connectRequested
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_disconnectRequested
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Field: m_disconnectReqSendBye
		Type: System.Boolean
		Offset in Defining Type: 0x12
		Has Default: False

	Field: m_disconnectMessage
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_connectionInitiator
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_remoteHailMessage
		Type: Lidgren.Network.NetIncomingMessage
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_lastHandshakeSendTime
		Type: System.Double
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_handshakeAttempts
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_sentPingTime
		Type: System.Double
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_sentPingNumber
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_averageRoundtripTime
		Type: System.Double
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_timeoutDeadline
		Type: System.Double
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_remoteTimeOffset
		Type: System.Double
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_expandMTUStatus
		Type: Lidgren.Network.NetConnection/ExpandMTUStatus
		Offset in Defining Type: 0x68
		Has Default: False

	Field: m_largestSuccessfulMTU
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: m_smallestFailedMTU
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: m_lastSentMTUAttemptSize
		Type: System.Int32
		Offset in Defining Type: 0x74
		Has Default: False

	Field: m_lastSentMTUAttemptTime
		Type: System.Double
		Offset in Defining Type: 0x78
		Has Default: False

	Field: m_mtuAttemptFails
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: m_currentMTU
		Type: System.Int32
		Offset in Defining Type: 0x84
		Has Default: False

	Field: m_peer
		Type: Lidgren.Network.NetPeer
		Offset in Defining Type: 0x88
		Has Default: False

	Field: m_peerConfiguration
		Type: Lidgren.Network.NetPeerConfiguration
		Offset in Defining Type: 0x90
		Has Default: False

	Field: m_status
		Type: Lidgren.Network.NetConnectionStatus
		Offset in Defining Type: 0x98
		Has Default: False

	Field: m_outputtedStatus
		Type: Lidgren.Network.NetConnectionStatus
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: m_visibleStatus
		Type: Lidgren.Network.NetConnectionStatus
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: m_remoteEndPoint
		Type: System.Net.IPEndPoint
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: m_sendChannels
		Type: Lidgren.Network.NetSenderChannelBase[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: m_receiveChannels
		Type: Lidgren.Network.NetReceiverChannelBase[]
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: m_localHailMessage
		Type: Lidgren.Network.NetOutgoingMessage
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: m_remoteUniqueIdentifier
		Type: System.Int64
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: m_queuedOutgoingAcks
		Type: Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: m_queuedIncomingAcks
		Type: Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<Lidgren.Network.NetMessageType,System.Int32>>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: m_sendBufferWritePtr
		Type: System.Int32
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: m_sendBufferNumMessages
		Type: System.Int32
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: m_tag
		Type: System.Object
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: m_statistics
		Type: Lidgren.Network.NetConnectionStatistics
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: UnconnectedHeartbeat:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039870D0
		Ram Offset 0x183987cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: ExecuteDisconnect:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03984100
		Ram Offset 0x183984d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: sendByeMessage
			Type: System.Boolean
			Default Value: 
	Method: SendConnect:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039864A0
		Ram Offset 0x1839870a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: SendConnectResponse:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039862B0
		Ram Offset 0x183986eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: onLibraryThread
			Type: System.Boolean
			Default Value: 
	Method: SendDisconnect:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03986740
		Ram Offset 0x183987340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onLibraryThread
			Type: System.Boolean
			Default Value: 
	Method: WriteLocalHail:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03987570
		Ram Offset 0x183988170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: om
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: SendConnectionEstablished:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039865F0
		Ram Offset 0x1839871f0
		Virtual Method Slot: 65535

	Method: ReceivedHandshake:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039852B0
		Ram Offset 0x183985eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
		Parameter 2:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: payloadLength
			Type: System.Int32
			Default Value: 
	Method: HandleConnectResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03984630
		Ram Offset 0x183985230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
		Parameter 2:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: payloadLength
			Type: System.Int32
			Default Value: 
	Method: ValidateHandshakeData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03987310
		Ram Offset 0x183987f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: payloadLength
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: hail
			Type: System.Byte[]
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03983F60
		Ram Offset 0x183984b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: byeMessage
			Type: System.String
			Default Value: 
	Method: get_AverageRoundtripTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x039878E0
		Ram Offset 0x1839884e0
		Virtual Method Slot: 65535

	Method: InitializeRemoteTimeOffset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03984F20
		Ram Offset 0x183985b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: remoteSendTime
			Type: System.Single
			Default Value: 
	Method: InitializePing:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03984EA0
		Ram Offset 0x183985aa0
		Virtual Method Slot: 65535

	Method: SendPing:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03986C00
		Ram Offset 0x183987800
		Virtual Method Slot: 65535

	Method: SendPong:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03986D50
		Ram Offset 0x183987950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pingNumber
			Type: System.Int32
			Default Value: 
	Method: ReceivedPong:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03986050
		Ram Offset 0x183986c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: pongNumber
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: remoteSendTime
			Type: System.Single
			Default Value: 
	Method: InitExpandMTU:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03984E40
		Ram Offset 0x183985a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: MTUExpansionHeartbeat:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03984FB0
		Ram Offset 0x183985bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: ExpandMTU:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039843A0
		Ram Offset 0x183984fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: SendExpandMTU:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03986890
		Ram Offset 0x183987490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: FinalizeMTU:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039845D0
		Ram Offset 0x1839851d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: SendMTUSuccess:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03986A30
		Ram Offset 0x183987630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: HandleExpandMTUSuccess:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03984750
		Ram Offset 0x183985350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: get_Peer:
		Accessibility: Public
		Return Type: Lidgren.Network.NetPeer
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: get_Status:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnectionStatus
		File Offset 0x019F5260
		Ram Offset 0x1819f5e60
		Virtual Method Slot: 65535

	Method: get_ActualStatus:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnectionStatus
		File Offset 0x019F2B60
		Ram Offset 0x1819f3760
		Virtual Method Slot: 65535

	Method: get_RemoteEndPoint:
		Accessibility: Public
		Return Type: System.Net.IPEndPoint
		File Offset 0x006138F0
		Ram Offset 0x1806144f0
		Virtual Method Slot: 65535

	Method: GetResendDelay:
		Accessibility: Assembly
		Return Type: System.Double
		File Offset 0x03984600
		Ram Offset 0x183985200
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039876A0
		Ram Offset 0x1839882a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: peer
			Type: Lidgren.Network.NetPeer
			Default Value: 
		Parameter 1:
			Name: remoteEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: MutateEndPoint:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00DA5450
		Ram Offset 0x180da6050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: ResetTimeout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03986280
		Ram Offset 0x183986e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: SetStatus:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03986EA0
		Ram Offset 0x183987aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: Lidgren.Network.NetConnectionStatus
			Default Value: 
		Parameter 1:
			Name: reason
			Type: System.String
			Default Value: 
	Method: Heartbeat:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03984780
		Ram Offset 0x183985380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: frameCounter
			Type: System.UInt32
			Default Value: 
	Method: QueueSendMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x039850E0
		Ram Offset 0x183985ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: om
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: seqNr
			Type: System.Int32
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x03986BC0
		Ram Offset 0x1839877c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
		Parameter 2:
			Name: sequenceChannel
			Type: System.Int32
			Default Value: 
	Method: EnqueueMessage:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetSendResult
		File Offset 0x03983FD0
		Ram Offset 0x183984bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
		Parameter 1:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
		Parameter 2:
			Name: sequenceChannel
			Type: System.Int32
			Default Value: 
	Method: CreateSenderChannel:
		Accessibility: Private
		Return Type: Lidgren.Network.NetSenderChannelBase
		File Offset 0x03983C70
		Ram Offset 0x183984870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
	Method: ReceivedLibraryMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03985810
		Ram Offset 0x183986410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
		Parameter 1:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: payloadLength
			Type: System.Int32
			Default Value: 
	Method: ReceivedMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03985FD0
		Ram Offset 0x183986bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: CreateReceiverChannel:
		Accessibility: Private
		Return Type: Lidgren.Network.NetReceiverChannelBase
		File Offset 0x03983950
		Ram Offset 0x183984550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
	Method: QueueAck:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03985040
		Ram Offset 0x183985c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
		Parameter 1:
			Name: sequenceNumber
			Type: System.Int32
			Default Value: 
	Method: Shutdown:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03987040
		Ram Offset 0x183987c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03987050
		Ram Offset 0x183987c50
		Virtual Method Slot: 3
