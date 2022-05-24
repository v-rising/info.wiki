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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_SocketConfig:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.SocketConfig
		File Offset 0x00D4CE20
		Ram Offset 0x180d4da20
		Virtual Method Slot: 65535

	Method: set_SocketConfig:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04470110
		Ram Offset 0x184470d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Network.Steam.Wrapper.SocketConfig
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044700B0
		Ram Offset 0x184470cb0
		Virtual Method Slot: 65535

	Method: OpenSocket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446FCD0
		Ram Offset 0x1844708d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketConfig
			Type: Stunlock.Network.Steam.Wrapper.SocketConfig
			Default Value: 
	Method: AcceptConnection:
		Accessibility: Public
		Return Type: Steamworks.EResult
		File Offset 0x0446FB20
		Ram Offset 0x184470720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionID
			Type: Steamworks.HSteamNetConnection
			Default Value: 
	Method: ShutdownSocket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446FE70
		Ram Offset 0x184470a70
		Virtual Method Slot: 65535

	Method: CloseConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0446FB30
		Ram Offset 0x184470730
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
		File Offset 0x0446FB60
		Ram Offset 0x184470760
		Virtual Method Slot: 4

	Method: GetQuickConnectionStatus:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.QuickConnectionStatus
		File Offset 0x0446FB70
		Ram Offset 0x184470770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionID
			Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
			Default Value: 