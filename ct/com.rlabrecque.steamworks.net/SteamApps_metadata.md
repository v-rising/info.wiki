Type: Steamworks.SteamApps:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCurrentGameLanguage:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F16360
		Ram Offset 0x184f17560
		Virtual Method Slot: 65535

	Method: GetCurrentBetaName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F161F0
		Ram Offset 0x184f173f0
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
		File Offset 0x04F16040
		Ram Offset 0x184f17240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: appID
			Type: Steamworks.AppId_t
			Default Value: 
	Method: GetAppOwner:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x04F16100
		Ram Offset 0x184f17300
		Virtual Method Slot: 65535

	Method: GetLaunchCommandLine:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F16420
		Ram Offset 0x184f17620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszCommandLine
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: cubCommandLine
			Type: System.Int32
			Default Value: 