Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _OnLog
		Type: Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback
		Offset in Defining Type: 0x82AD0
		Has Default: False

	Method: get_Initialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7D3A0
		Ram Offset 0x185d7e5a0
		Virtual Method Slot: 65535

	Method: InitializeLogging:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7C290
		Ram Offset 0x185d7d490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: logLevel
			Type: Steamworks.ESteamNetworkingSocketsDebugOutputType
			Default Value: 
		Parameter 1:
			Name: captureSteamAPILogs
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: captureSteamNetworkingLogs
			Type: System.Boolean
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7D270
		Ram Offset 0x185d7e470
		Virtual Method Slot: 65535

	Method: OnLog:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D7C3E0
		Ram Offset 0x185d7d5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: Stunlock.Network.Steam.Wrapper.LogSource
			Default Value: 
		Parameter 1:
			Name: type
			Type: Steamworks.ESteamNetworkingSocketsDebugOutputType
			Default Value: 
		Parameter 2:
			Name: messagePtr
			Type: System.IntPtr
			Default Value: 