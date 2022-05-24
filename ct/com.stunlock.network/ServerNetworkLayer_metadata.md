Type: Stunlock.Network.ServerNetworkLayer:
	Base Class: 
		System.Object

	Interfaces:
		Stunlock.Network.IServerNetworkLayer

	Nested Types:
		Stunlock.Network.ServerNetworkLayer/UserConnectState
		Stunlock.Network.ServerNetworkLayer/UserState
		Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval

	Field: _Callbacks
		Type: Stunlock.Network.ServerNetworkLayerCallbacks
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _TransportLayer
		Type: Stunlock.Network.IServerTransportLayer
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ConnectionIdToUserState
		Type: System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ConnectionsWaitingForApproval
		Type: System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _DenyMessageBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _DenyData
		Type: Stunlock.Network.NetBufferOut
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _IsLoadingFinished
		Type: System.Boolean
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _PreviousIsLoadingFinished
		Type: System.Boolean
		Offset in Defining Type: 0x81
		Has Default: False

	Field: _LoadingData
		Type: Stunlock.Network.NetBufferOut
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _LastLoadingSync
		Type: System.Double
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x05E56FA0
		Ram Offset 0x185e581a0
		Virtual Method Slot: 4

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E57070
		Ram Offset 0x185e58270
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: get_ConnectionsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E56EE0
		Ram Offset 0x185e580e0
		Virtual Method Slot: 6

	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportStats
		File Offset 0x05E55600
		Ram Offset 0x185e56800
		Virtual Method Slot: 7

	Method: GetConnectAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E55390
		Ram Offset 0x185e56590
		Virtual Method Slot: 17

		Parameter 0:
			Name: primary
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
		Parameter 1:
			Name: secondary
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E56AF0
		Ram Offset 0x185e57cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callbacks
			Type: Stunlock.Network.ServerNetworkLayerCallbacks
			Default Value: 
		Parameter 1:
			Name: transportLayer
			Type: Stunlock.Network.IServerTransportLayer
			Default Value: 
	Method: SetLoadingState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E567C0
		Ram Offset 0x185e579c0
		Virtual Method Slot: 9

		Parameter 0:
			Name: finished
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: data
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E56950
		Ram Offset 0x185e57b50
		Virtual Method Slot: 10

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: ApproveWaitingClients:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E54A10
		Ram Offset 0x185e55c10
		Virtual Method Slot: 65535

	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E55860
		Ram Offset 0x185e56a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: incomingMessage
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: OnUserConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E55FF0
		Ram Offset 0x185e571f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: OnUserDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E561A0
		Ram Offset 0x185e573a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: changeReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 2:
			Name: extraData
			Type: System.String
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x05E56660
		Ram Offset 0x185e57860
		Virtual Method Slot: 8

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: message
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 2:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E567F0
		Ram Offset 0x185e579f0
		Virtual Method Slot: 11

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Approve:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E54DA0
		Ram Offset 0x185e55fa0
		Virtual Method Slot: 12

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: SendHailData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E56560
		Ram Offset 0x185e57760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: SendDenyData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E564E0
		Ram Offset 0x185e576e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: denyData
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: SendLoadingSync:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E565E0
		Ram Offset 0x185e577e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: loadingData
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deny:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E55000
		Ram Offset 0x185e56200
		Virtual Method Slot: 13

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 2:
			Name: extraMessage
			Type: System.String
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E55200
		Ram Offset 0x185e56400
		Virtual Method Slot: 14

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 2:
			Name: extraMessage
			Type: System.String
			Default Value: 
	Method: GetLatency:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x05E55460
		Ram Offset 0x185e56660
		Virtual Method Slot: 15

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: IsConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E556C0
		Ram Offset 0x185e568c0
		Virtual Method Slot: 16

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 