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
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 4

	Method: get_ConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x0450B370
		Ram Offset 0x18450bf70
		Virtual Method Slot: 5

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x0450B460
		Ram Offset 0x18450c060
		Virtual Method Slot: 6

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450B530
		Ram Offset 0x18450c130
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportStats
		File Offset 0x0450A680
		Ram Offset 0x18450b280
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450AFE0
		Ram Offset 0x18450bbe0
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
		File Offset 0x0450A8A0
		Ram Offset 0x18450b4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: OnConnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0450A740
		Ram Offset 0x18450b340
		Virtual Method Slot: 65535

	Method: SendHailMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0450AC30
		Ram Offset 0x18450b830
		Virtual Method Slot: 65535

	Method: SendLoadingComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450AC90
		Ram Offset 0x18450b890
		Virtual Method Slot: 14

	Method: OnDisconnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0450AAE0
		Ram Offset 0x18450b6e0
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
		File Offset 0x0450AF80
		Ram Offset 0x18450bb80
		Virtual Method Slot: 12

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450AEF0
		Ram Offset 0x18450baf0
		Virtual Method Slot: 13

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x0450ADE0
		Ram Offset 0x18450b9e0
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
		File Offset 0x0450A360
		Ram Offset 0x18450af60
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
		File Offset 0x0450A610
		Ram Offset 0x18450b210
		Virtual Method Slot: 11

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 