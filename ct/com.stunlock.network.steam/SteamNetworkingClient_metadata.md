Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: _MessageHandler
		Type: Stunlock.Network.Steam.Wrapper.MessageHandler
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ConnectionID
		Type: System.Nullable`1<Steamworks.HSteamNetConnection>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ConnectionID:
		Accessibility: Public
		Return Type: System.Nullable`1<Steamworks.HSteamNetConnection>
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7C210
		Ram Offset 0x185d7d410
		Virtual Method Slot: 65535

	Method: StartConnectIP:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7BD80
		Ram Offset 0x185d7cf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
	Method: StartConnectP2P:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7BF40
		Ram Offset 0x185d7d140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverId
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 1:
			Name: steamVirtualPort
			Type: System.Int32
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Steamworks.EResult
		File Offset 0x05D7BCC0
		Ram Offset 0x185d7cec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bytes
			Type: Stunlock.Network.Steam.Wrapper.ByteArray
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: GetNextMessage:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7B9F0
		Ram Offset 0x185d7cbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: RecycleMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7BC50
		Ram Offset 0x185d7ce50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: CloseConnection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7B8F0
		Ram Offset 0x185d7caf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notifyRemoteReason
			Type: Steamworks.ESteamNetConnectionEnd
			Default Value: 
		Parameter 1:
			Name: enableLinger
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: debugMessage
			Type: System.String
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7B990
		Ram Offset 0x185d7cb90
		Virtual Method Slot: 4

	Method: PollNewMessages:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7BBC0
		Ram Offset 0x185d7cdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxMessageCount
			Type: System.Int32
			Default Value: 10
	Method: TryGetNewConnectionUpdate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7C150
		Ram Offset 0x185d7d350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionChange
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: TryGetCurrentConnectionState:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7C070
		Ram Offset 0x185d7d270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionState
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: GetQuickConnectionStatus:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.QuickConnectionStatus
		File Offset 0x05D7BA10
		Ram Offset 0x185d7cc10
		Virtual Method Slot: 65535
