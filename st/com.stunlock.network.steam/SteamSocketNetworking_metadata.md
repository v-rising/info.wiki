Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking/Config
		Stunlock.Network.Steam.Wrapper.SteamSocketNetworking/AuthType

	Static Field: _CurrentAuthType
		Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking/AuthType
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _OngoingInitialization
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: _InitializeSuccess
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Static Field: _Config
		Type: System.Nullable`1<Stunlock.Network.Steam.Wrapper.SteamSocketNetworking/Config>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _GameServerSteamID
		Type: System.Nullable`1<Steamworks.CSteamID>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_HasBegunInitializing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04474770
		Ram Offset 0x184475370
		Virtual Method Slot: 65535

	Method: get_IsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x044747B0
		Ram Offset 0x1844753b0
		Virtual Method Slot: 65535

	Method: HasInitializeFinished:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04474160
		Ram Offset 0x184474d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initializeSuccess
			Type: System.Boolean
			Default Value: 
	Method: BeginInitialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04473E30
		Ram Offset 0x184474a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking/Config
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044743D0
		Ram Offset 0x184474fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: runSteamworksCallbacks
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: updateNetConnections
			Type: System.Boolean
			Default Value: True
	Method: TryGetGameServerSteamID:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04474350
		Ram Offset 0x184474f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: TryGetFakeIP:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04474320
		Ram Offset 0x184474f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fakeIp
			Type: Steamworks.SteamNetworkingFakeIPResult_t
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044741C0
		Ram Offset 0x184474dc0
		Virtual Method Slot: 65535
