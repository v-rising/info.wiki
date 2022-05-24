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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AcceptConnection:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02ABFCC0
		Ram Offset 0x182ac0ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.AcceptConnectionOptions
			Default Value: 
	Method: AddNotifyIncomingPacketQueueFull:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x02ABFD70
		Ram Offset 0x182ac0f70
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
		File Offset 0x02ABFED0
		Ram Offset 0x182ac10d0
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
		File Offset 0x02AC0030
		Ram Offset 0x182ac1230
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
		File Offset 0x02AC0190
		Ram Offset 0x182ac1390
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
		File Offset 0x02AC02F0
		Ram Offset 0x182ac14f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.ClearPacketQueueOptions
			Default Value: 
	Method: CloseConnection:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02AC03A0
		Ram Offset 0x182ac15a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.CloseConnectionOptions
			Default Value: 
	Method: CloseConnections:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02AC0450
		Ram Offset 0x182ac1650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.CloseConnectionsOptions
			Default Value: 
	Method: GetNATType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02AC0500
		Ram Offset 0x182ac1700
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
		File Offset 0x02AC05E0
		Ram Offset 0x182ac17e0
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
		File Offset 0x02AC06C0
		Ram Offset 0x182ac18c0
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
		File Offset 0x02AC0830
		Ram Offset 0x182ac1a30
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
		File Offset 0x02AC0930
		Ram Offset 0x182ac1b30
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
		File Offset 0x02AC0D30
		Ram Offset 0x182ac1f30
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
		File Offset 0x02AC0E70
		Ram Offset 0x182ac2070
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
		File Offset 0x02AC1040
		Ram Offset 0x182ac2240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerConnectionClosed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC10B0
		Ram Offset 0x182ac22b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerConnectionEstablished:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC1120
		Ram Offset 0x182ac2320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: RemoveNotifyPeerConnectionRequest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC1190
		Ram Offset 0x182ac2390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: SendPacket:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02AC1200
		Ram Offset 0x182ac2400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SendPacketOptions
			Default Value: 
	Method: SetPacketQueueSize:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02AC12B0
		Ram Offset 0x182ac24b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptions
			Default Value: 
	Method: SetPortRange:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02AC1360
		Ram Offset 0x182ac2560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SetPortRangeOptions
			Default Value: 
	Method: SetRelayControl:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02AC1410
		Ram Offset 0x182ac2610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.P2P.SetRelayControlOptions
			Default Value: 
	Method: OnIncomingConnectionRequestCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AC0A10
		Ram Offset 0x182ac1c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnIncomingPacketQueueFullCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AC0AB0
		Ram Offset 0x182ac1cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPeerConnectionEstablishedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AC0B50
		Ram Offset 0x182ac1d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryNATTypeCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AC0BF0
		Ram Offset 0x182ac1df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRemoteConnectionClosedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02AC0C90
		Ram Offset 0x182ac1e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 