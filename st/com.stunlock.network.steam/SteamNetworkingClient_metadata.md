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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04472C60
		Ram Offset 0x184473860
		Virtual Method Slot: 65535

	Method: StartConnectIP:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044727D0
		Ram Offset 0x1844733d0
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
		File Offset 0x04472990
		Ram Offset 0x184473590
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
		File Offset 0x04472710
		Ram Offset 0x184473310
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
		File Offset 0x04472440
		Ram Offset 0x184473040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: RecycleMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044726A0
		Ram Offset 0x1844732a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: CloseConnection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04472340
		Ram Offset 0x184472f40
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
		File Offset 0x044723E0
		Ram Offset 0x184472fe0
		Virtual Method Slot: 4

	Method: PollNewMessages:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04472610
		Ram Offset 0x184473210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxMessageCount
			Type: System.Int32
			Default Value: 10
	Method: TryGetNewConnectionUpdate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04472BA0
		Ram Offset 0x1844737a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionChange
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: TryGetCurrentConnectionState:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04472AC0
		Ram Offset 0x1844736c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionState
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: GetQuickConnectionStatus:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.QuickConnectionStatus
		File Offset 0x04472460
		Ram Offset 0x184473060
		Virtual Method Slot: 65535
