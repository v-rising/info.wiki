Type: Steamworks.SteamGameServer:
	Base Class: 
		System.Object

	Interfaces:

	Method: SetProduct:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1C040
		Ram Offset 0x184f1d240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszProduct
			Type: System.String
			Default Value: 
	Method: SetGameDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B590
		Ram Offset 0x184f1c790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszGameDescription
			Type: System.String
			Default Value: 
	Method: SetModDir:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1BDE0
		Ram Offset 0x184f1cfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszModDir
			Type: System.String
			Default Value: 
	Method: SetDedicatedServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B330
		Ram Offset 0x184f1c530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bDedicated
			Type: System.Boolean
			Default Value: 
	Method: LogOnAnonymous:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B100
		Ram Offset 0x184f1c300
		Virtual Method Slot: 65535

	Method: LogOff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B050
		Ram Offset 0x184f1c250
		Virtual Method Slot: 65535

	Method: BLoggedOn:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F1A8F0
		Ram Offset 0x184f1baf0
		Virtual Method Slot: 65535

	Method: BSecure:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F1A9A0
		Ram Offset 0x184f1bba0
		Virtual Method Slot: 65535

	Method: GetSteamID:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x04F1AF60
		Ram Offset 0x184f1c160
		Virtual Method Slot: 65535

	Method: SetMaxPlayerCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1BD20
		Ram Offset 0x184f1cf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cPlayersMax
			Type: System.Int32
			Default Value: 
	Method: SetBotPlayerCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B270
		Ram Offset 0x184f1c470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cBotplayers
			Type: System.Int32
			Default Value: 
	Method: SetServerName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1C1E0
		Ram Offset 0x184f1d3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszServerName
			Type: System.String
			Default Value: 
	Method: SetMapName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1BB80
		Ram Offset 0x184f1cd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszMapName
			Type: System.String
			Default Value: 
	Method: SetPasswordProtected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1BF80
		Ram Offset 0x184f1d180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bPasswordProtected
			Type: System.Boolean
			Default Value: 
	Method: SetKeyValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B8D0
		Ram Offset 0x184f1cad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pKey
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: pValue
			Type: System.String
			Default Value: 
	Method: SetGameTags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B730
		Ram Offset 0x184f1c930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchGameTags
			Type: System.String
			Default Value: 
	Method: SetGameData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B3F0
		Ram Offset 0x184f1c5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchGameData
			Type: System.String
			Default Value: 
	Method: SetAdvertiseServerActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1B1B0
		Ram Offset 0x184f1c3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bActive
			Type: System.Boolean
			Default Value: 
	Method: BeginAuthSession:
		Accessibility: Public
		Return Type: Steamworks.EBeginAuthSessionResult
		File Offset 0x04F1AC20
		Ram Offset 0x184f1be20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pAuthTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: cbAuthTicket
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: EndAuthSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1ADD0
		Ram Offset 0x184f1bfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: CancelAuthTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1AD10
		Ram Offset 0x184f1bf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hAuthTicket
			Type: Steamworks.HAuthTicket
			Default Value: 
	Method: UserHasLicenseForApp:
		Accessibility: Public
		Return Type: Steamworks.EUserHasLicenseForAppResult
		File Offset 0x04F1C380
		Ram Offset 0x184f1d580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 1:
			Name: appID
			Type: Steamworks.AppId_t
			Default Value: 
	Method: GetPublicIP:
		Accessibility: Public
		Return Type: Steamworks.SteamIPAddress_t
		File Offset 0x04F1AE90
		Ram Offset 0x184f1c090
		Virtual Method Slot: 65535

	Method: BUpdateUserData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F1AA50
		Ram Offset 0x184f1bc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamIDUser
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 1:
			Name: pchPlayerName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: uScore
			Type: System.UInt32
			Default Value: 