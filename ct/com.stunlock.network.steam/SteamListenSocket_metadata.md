Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: _SocketID
		Type: System.Nullable`1<Steamworks.HSteamListenSocket>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <SocketConfig>k__BackingField
		Type: Stunlock.Network.Steam.Wrapper.SocketConfig
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_SocketID:
		Accessibility: Public
		Return Type: System.Nullable`1<Steamworks.HSteamListenSocket>
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: get_SocketConfig:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.SocketConfig
		File Offset 0x01DCA4D0
		Ram Offset 0x181dcb6d0
		Virtual Method Slot: 65535

	Method: set_SocketConfig:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D796C0
		Ram Offset 0x185d7a8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Network.Steam.Wrapper.SocketConfig
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D79660
		Ram Offset 0x185d7a860
		Virtual Method Slot: 65535

	Method: OpenSocket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D79280
		Ram Offset 0x185d7a480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketConfig
			Type: Stunlock.Network.Steam.Wrapper.SocketConfig
			Default Value: 
	Method: AcceptConnection:
		Accessibility: Public
		Return Type: Steamworks.EResult
		File Offset 0x05D790D0
		Ram Offset 0x185d7a2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionID
			Type: Steamworks.HSteamNetConnection
			Default Value: 
	Method: ShutdownSocket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D79420
		Ram Offset 0x185d7a620
		Virtual Method Slot: 65535

	Method: CloseConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D790E0
		Ram Offset 0x185d7a2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionID
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 1:
			Name: notifyRemoteReason
			Type: Steamworks.ESteamNetConnectionEnd
			Default Value: 
		Parameter 2:
			Name: enableLinger
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: debugMessage
			Type: System.String
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D79110
		Ram Offset 0x185d7a310
		Virtual Method Slot: 4

	Method: GetQuickConnectionStatus:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.QuickConnectionStatus
		File Offset 0x05D79120
		Ram Offset 0x185d7a320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionID
			Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
			Default Value: 