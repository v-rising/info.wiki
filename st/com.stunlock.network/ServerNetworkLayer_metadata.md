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
		File Offset 0x04513660
		Ram Offset 0x184514260
		Virtual Method Slot: 4

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04513730
		Ram Offset 0x184514330
		Virtual Method Slot: 5

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: get_ConnectionsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x045135A0
		Ram Offset 0x1845141a0
		Virtual Method Slot: 6

	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportStats
		File Offset 0x04511CC0
		Ram Offset 0x1845128c0
		Virtual Method Slot: 7

	Method: GetConnectAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04511A50
		Ram Offset 0x184512650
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
		File Offset 0x045131B0
		Ram Offset 0x184513db0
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
		File Offset 0x04512E80
		Ram Offset 0x184513a80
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
		File Offset 0x04513010
		Ram Offset 0x184513c10
		Virtual Method Slot: 10

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: ApproveWaitingClients:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x045110D0
		Ram Offset 0x184511cd0
		Virtual Method Slot: 65535

	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04511F20
		Ram Offset 0x184512b20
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
		File Offset 0x045126B0
		Ram Offset 0x1845132b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: OnUserDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04512860
		Ram Offset 0x184513460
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
		File Offset 0x04512D20
		Ram Offset 0x184513920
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
		File Offset 0x04512EB0
		Ram Offset 0x184513ab0
		Virtual Method Slot: 11

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Approve:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04511460
		Ram Offset 0x184512060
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
		File Offset 0x04512C20
		Ram Offset 0x184513820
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
		File Offset 0x04512BA0
		Ram Offset 0x1845137a0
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
		File Offset 0x04512CA0
		Ram Offset 0x1845138a0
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
		File Offset 0x045116C0
		Ram Offset 0x1845122c0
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
		File Offset 0x045118C0
		Ram Offset 0x1845124c0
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
		File Offset 0x04511B20
		Ram Offset 0x184512720
		Virtual Method Slot: 15

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: IsConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04511D80
		Ram Offset 0x184512980
		Virtual Method Slot: 16

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 