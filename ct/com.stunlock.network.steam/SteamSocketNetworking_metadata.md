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
		File Offset 0x05D7DD20
		Ram Offset 0x185d7ef20
		Virtual Method Slot: 65535

	Method: get_IsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7DD60
		Ram Offset 0x185d7ef60
		Virtual Method Slot: 65535

	Method: HasInitializeFinished:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7D710
		Ram Offset 0x185d7e910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initializeSuccess
			Type: System.Boolean
			Default Value: 
	Method: BeginInitialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7D3E0
		Ram Offset 0x185d7e5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: config
			Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworking/Config
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7D980
		Ram Offset 0x185d7eb80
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
		File Offset 0x05D7D900
		Ram Offset 0x185d7eb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: TryGetFakeIP:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7D8D0
		Ram Offset 0x185d7ead0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fakeIp
			Type: Steamworks.SteamNetworkingFakeIPResult_t
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7D770
		Ram Offset 0x185d7e970
		Virtual Method Slot: 65535
