Type: Epic.OnlineServices.P2P.P2PInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AcceptconnectionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetportrangeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetpacketqueuesizeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SendpacketApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: ReceivepacketApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QuerynattypeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: MaxQueueSizeUnlimited
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: MaxPacketSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1170

	Static Field: MaxConnections
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: GetrelaycontrolApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SetrelaycontrolApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetportrangeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetnextreceivedpacketsizeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: GetnattypeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CloseconnectionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CloseconnectionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ClearpacketqueueApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifypeerconnectionrequestApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifypeerconnectionestablishedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifypeerconnectionclosedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AddnotifyincomingpacketqueuefullApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetpacketqueueinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SocketidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AcceptConnection:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60480
		Ram Offset 0x184b61080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.AcceptConnectionOptions
			Default Value: 
	Method: AddNotifyIncomingPacketQueueFull:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04B60530
		Ram Offset 0x184b61130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.AddNotifyIncomingPacketQueueFullOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: incomingPacketQueueFullHandler
			Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullCallback
			Default Value: 
	Method: AddNotifyPeerConnectionClosed:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04B60690
		Ram Offset 0x184b61290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionClosedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: connectionClosedHandler
			Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedCallback
			Default Value: 
	Method: AddNotifyPeerConnectionEstablished:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04B607F0
		Ram Offset 0x184b613f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: connectionEstablishedHandler
			Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedCallback
			Default Value: 
	Method: AddNotifyPeerConnectionRequest:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04B60950
		Ram Offset 0x184b61550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.AddNotifyPeerConnectionRequestOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: connectionRequestHandler
			Type: Epic.OnlineServices.P2P.OnIncomingConnectionRequestCallback
			Default Value: 
	Method: ClearPacketQueue:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60AB0
		Ram Offset 0x184b616b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.ClearPacketQueueOptions
			Default Value: 
	Method: CloseConnection:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60B60
		Ram Offset 0x184b61760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.CloseConnectionOptions
			Default Value: 
	Method: CloseConnections:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60C10
		Ram Offset 0x184b61810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.CloseConnectionsOptions
			Default Value: 
	Method: GetNATType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60CC0
		Ram Offset 0x184b618c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.GetNATTypeOptions
			Default Value: 
		Parameter 1:
			Name: outNATType
			Type: Epic.OnlineServices.P2P.NATType
			Default Value: 
	Method: GetNextReceivedPacketSize:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60DA0
		Ram Offset 0x184b619a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptions
			Default Value: 
		Parameter 1:
			Name: outPacketSizeBytes
			Type: System.UInt32
			Default Value: 
	Method: GetPacketQueueInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60E80
		Ram Offset 0x184b61a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.GetPacketQueueInfoOptions
			Default Value: 
		Parameter 1:
			Name: outPacketQueueInfo
			Type: Epic.OnlineServices.P2P.PacketQueueInfo
			Default Value: 
	Method: GetPortRange:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B60FF0
		Ram Offset 0x184b61bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.GetPortRangeOptions
			Default Value: 
		Parameter 1:
			Name: outPort
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: outNumAdditionalPortsToTry
			Type: System.UInt16
			Default Value: 
	Method: GetRelayControl:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B610F0
		Ram Offset 0x184b61cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.GetRelayControlOptions
			Default Value: 
		Parameter 1:
			Name: outRelayControl
			Type: Epic.OnlineServices.P2P.RelayControl
			Default Value: 
	Method: QueryNATType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B614F0
		Ram Offset 0x184b620f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.QueryNATTypeOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteCallback
			Default Value: 
	Method: ReceivePacket:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B61630
		Ram Offset 0x184b62230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.ReceivePacketOptions
			Default Value: 
		Parameter 1:
			Name: outPeerId
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
		Parameter 2:
			Name: outSocketId
			Type: Epic.OnlineServices.P2P.SocketId
			Default Value: 
		Parameter 3:
			Name: outChannel
			Type: System.Byte
			Default Value: 
		Parameter 4:
			Name: outData
			Type: System.Byte[]
			Default Value: 
	Method: RemoveNotifyIncomingPacketQueueFull:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B61800
		Ram Offset 0x184b62400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerConnectionClosed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B61870
		Ram Offset 0x184b62470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerConnectionEstablished:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B618E0
		Ram Offset 0x184b624e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerConnectionRequest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B61950
		Ram Offset 0x184b62550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SendPacket:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B619C0
		Ram Offset 0x184b625c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SendPacketOptions
			Default Value: 
	Method: SetPacketQueueSize:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B61A70
		Ram Offset 0x184b62670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptions
			Default Value: 
	Method: SetPortRange:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B61B20
		Ram Offset 0x184b62720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SetPortRangeOptions
			Default Value: 
	Method: SetRelayControl:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04B61BD0
		Ram Offset 0x184b627d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SetRelayControlOptions
			Default Value: 
	Method: OnIncomingConnectionRequestCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B611D0
		Ram Offset 0x184b61dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnIncomingPacketQueueFullCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B61270
		Ram Offset 0x184b61e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPeerConnectionEstablishedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B61310
		Ram Offset 0x184b61f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryNATTypeCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B613B0
		Ram Offset 0x184b61fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRemoteConnectionClosedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04B61450
		Ram Offset 0x184b62050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 