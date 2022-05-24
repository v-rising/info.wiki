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
		File Offset 0x050BD540
		Ram Offset 0x1850be740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: ExecuteDisconnect:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BA570
		Ram Offset 0x1850bb770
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
		File Offset 0x050BC910
		Ram Offset 0x1850bdb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: SendConnectResponse:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BC720
		Ram Offset 0x1850bd920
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
		File Offset 0x050BCBB0
		Ram Offset 0x1850bddb0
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
		File Offset 0x050BD9E0
		Ram Offset 0x1850bebe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: om
			Type: Lidgren.Network.NetOutgoingMessage
			Default Value: 
	Method: SendConnectionEstablished:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BCA60
		Ram Offset 0x1850bdc60
		Virtual Method Slot: 65535

	Method: ReceivedHandshake:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BB720
		Ram Offset 0x1850bc920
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
		File Offset 0x050BAAA0
		Ram Offset 0x1850bbca0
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
		File Offset 0x050BD780
		Ram Offset 0x1850be980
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
		File Offset 0x050BA3D0
		Ram Offset 0x1850bb5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: byeMessage
			Type: System.String
			Default Value: 
	Method: get_AverageRoundtripTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x050BDD50
		Ram Offset 0x1850bef50
		Virtual Method Slot: 65535

	Method: InitializeRemoteTimeOffset:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BB390
		Ram Offset 0x1850bc590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: remoteSendTime
			Type: System.Single
			Default Value: 
	Method: InitializePing:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BB310
		Ram Offset 0x1850bc510
		Virtual Method Slot: 65535

	Method: SendPing:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BD070
		Ram Offset 0x1850be270
		Virtual Method Slot: 65535

	Method: SendPong:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BD1C0
		Ram Offset 0x1850be3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pingNumber
			Type: System.Int32
			Default Value: 
	Method: ReceivedPong:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BC4C0
		Ram Offset 0x1850bd6c0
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
		File Offset 0x050BB2B0
		Ram Offset 0x1850bc4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: MTUExpansionHeartbeat:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050BB420
		Ram Offset 0x1850bc620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: ExpandMTU:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050BA810
		Ram Offset 0x1850bba10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: SendExpandMTU:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050BCD00
		Ram Offset 0x1850bdf00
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
		File Offset 0x050BAA40
		Ram Offset 0x1850bbc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: SendMTUSuccess:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050BCEA0
		Ram Offset 0x1850be0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: HandleExpandMTUSuccess:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050BABC0
		Ram Offset 0x1850bbdc0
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
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: get_Status:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnectionStatus
		File Offset 0x00C88A90
		Ram Offset 0x180c89c90
		Virtual Method Slot: 65535

	Method: get_ActualStatus:
		Accessibility: Public
		Return Type: Lidgren.Network.NetConnectionStatus
		File Offset 0x00C862C0
		Ram Offset 0x180c874c0
		Virtual Method Slot: 65535

	Method: get_RemoteEndPoint:
		Accessibility: Public
		Return Type: System.Net.IPEndPoint
		File Offset 0x00C71EE0
		Ram Offset 0x180c730e0
		Virtual Method Slot: 65535

	Method: GetResendDelay:
		Accessibility: Assembly
		Return Type: System.Double
		File Offset 0x050BAA70
		Ram Offset 0x1850bbc70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BDB10
		Ram Offset 0x1850bed10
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
		File Offset 0x00C864B0
		Ram Offset 0x180c876b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: ResetTimeout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BC6F0
		Ram Offset 0x1850bd8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: now
			Type: System.Double
			Default Value: 
	Method: SetStatus:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BD310
		Ram Offset 0x1850be510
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
		File Offset 0x050BABF0
		Ram Offset 0x1850bbdf0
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
		File Offset 0x050BB550
		Ram Offset 0x1850bc750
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
		File Offset 0x050BD030
		Ram Offset 0x1850be230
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
		File Offset 0x050BA440
		Ram Offset 0x1850bb640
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
		File Offset 0x050BA0E0
		Ram Offset 0x1850bb2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
	Method: ReceivedLibraryMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BBC80
		Ram Offset 0x1850bce80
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
		File Offset 0x050BC440
		Ram Offset 0x1850bd640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: CreateReceiverChannel:
		Accessibility: Private
		Return Type: Lidgren.Network.NetReceiverChannelBase
		File Offset 0x050B9DC0
		Ram Offset 0x1850bafc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
	Method: QueueAck:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x050BB4B0
		Ram Offset 0x1850bc6b0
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
		File Offset 0x050BD4B0
		Ram Offset 0x1850be6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x050BD4C0
		Ram Offset 0x1850be6c0
		Virtual Method Slot: 3
