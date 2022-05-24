Type: Steamworks.SteamApps:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCurrentGameLanguage:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0375B3F0
		Ram Offset 0x18375bff0
		Virtual Method Slot: 65535

	Method: GetCurrentBetaName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375B280
		Ram Offset 0x18375be80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: cchNameBufferSize
			Type: System.Int32
			Default Value: 
	Method: BIsAppInstalled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375B0D0
		Ram Offset 0x18375bcd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: appID
			Type: Steamworks.AppId_t
			Default Value: 
	Method: GetAppOwner:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x0375B190
		Ram Offset 0x18375bd90
		Virtual Method Slot: 65535

	Method: GetLaunchCommandLine:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0375B4B0
		Ram Offset 0x18375c0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszCommandLine
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: cubCommandLine
			Type: System.Int32
			Default Value: 