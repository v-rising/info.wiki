Type: Stunlock.Network.ClientNetworkLayer:
	Base Class: 
		System.Object

	Interfaces:
		Stunlock.Network.IClientNetworkLayer

	Field: _Callbacks
		Type: Stunlock.Network.ClientNetworkLayerCallbacks
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _TransportLayer
		Type: Stunlock.Network.IClientTransportLayer
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ConnectState
		Type: Stunlock.Network.ClientConnectState
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _HailMessageBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _HailMessage
		Type: Stunlock.Network.NetBufferOut
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _LoadingCompleteMessageBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _LoadingCompleteMessage
		Type: Stunlock.Network.NetBufferOut
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ExtraChangeReason
		Type: Stunlock.Network.ConnectionStatusChangeReason
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _ExtraDisconnectData
		Type: System.String
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: get_ConnectState:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectState
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 4

	Method: get_ConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x05E4ECB0
		Ram Offset 0x185e4feb0
		Virtual Method Slot: 5

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x05E4EDA0
		Ram Offset 0x185e4ffa0
		Virtual Method Slot: 6

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4EE70
		Ram Offset 0x185e50070
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportStats
		File Offset 0x05E4DFC0
		Ram Offset 0x185e4f1c0
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4E920
		Ram Offset 0x185e4fb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callbacks
			Type: Stunlock.Network.ClientNetworkLayerCallbacks
			Default Value: 
		Parameter 1:
			Name: transportLayer
			Type: Stunlock.Network.IClientTransportLayer
			Default Value: 
	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E4E1E0
		Ram Offset 0x185e4f3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: OnConnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E4E080
		Ram Offset 0x185e4f280
		Virtual Method Slot: 65535

	Method: SendHailMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E4E570
		Ram Offset 0x185e4f770
		Virtual Method Slot: 65535

	Method: SendLoadingComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4E5D0
		Ram Offset 0x185e4f7d0
		Virtual Method Slot: 14

	Method: OnDisconnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E4E420
		Ram Offset 0x185e4f620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: changeReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 1:
			Name: extraData
			Type: System.String
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4E8C0
		Ram Offset 0x185e4fac0
		Virtual Method Slot: 12

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4E830
		Ram Offset 0x185e4fa30
		Virtual Method Slot: 13

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x05E4E720
		Ram Offset 0x185e4f920
		Virtual Method Slot: 9

		Parameter 0:
			Name: message
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4DCA0
		Ram Offset 0x185e4eea0
		Virtual Method Slot: 10

		Parameter 0:
			Name: connectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4DF50
		Ram Offset 0x185e4f150
		Virtual Method Slot: 11

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 