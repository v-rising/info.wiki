Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _OnLog
		Type: Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback
		Offset in Defining Type: 0x2D8540
		Has Default: False

	Method: get_Initialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04473DF0
		Ram Offset 0x1844749f0
		Virtual Method Slot: 65535

	Method: InitializeLogging:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04472CE0
		Ram Offset 0x1844738e0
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
		File Offset 0x04473CC0
		Ram Offset 0x1844748c0
		Virtual Method Slot: 65535

	Method: OnLog:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04472E30
		Ram Offset 0x184473a30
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