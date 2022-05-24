Type: Steamworks.SteamGameServer:
	Base Class: 
		System.Object

	Interfaces:

	Method: SetProduct:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037610D0
		Ram Offset 0x183761cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszProduct
			Type: System.String
			Default Value: 
	Method: SetGameDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760620
		Ram Offset 0x183761220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszGameDescription
			Type: System.String
			Default Value: 
	Method: SetModDir:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760E70
		Ram Offset 0x183761a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszModDir
			Type: System.String
			Default Value: 
	Method: SetDedicatedServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037603C0
		Ram Offset 0x183760fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bDedicated
			Type: System.Boolean
			Default Value: 
	Method: LogOnAnonymous:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760190
		Ram Offset 0x183760d90
		Virtual Method Slot: 65535

	Method: LogOff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037600E0
		Ram Offset 0x183760ce0
		Virtual Method Slot: 65535

	Method: BLoggedOn:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375F980
		Ram Offset 0x183760580
		Virtual Method Slot: 65535

	Method: BSecure:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375FA30
		Ram Offset 0x183760630
		Virtual Method Slot: 65535

	Method: GetSteamID:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x0375FFF0
		Ram Offset 0x183760bf0
		Virtual Method Slot: 65535

	Method: SetMaxPlayerCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760DB0
		Ram Offset 0x1837619b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cPlayersMax
			Type: System.Int32
			Default Value: 
	Method: SetBotPlayerCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760300
		Ram Offset 0x183760f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cBotplayers
			Type: System.Int32
			Default Value: 
	Method: SetServerName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03761270
		Ram Offset 0x183761e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszServerName
			Type: System.String
			Default Value: 
	Method: SetMapName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760C10
		Ram Offset 0x183761810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pszMapName
			Type: System.String
			Default Value: 
	Method: SetPasswordProtected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03761010
		Ram Offset 0x183761c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bPasswordProtected
			Type: System.Boolean
			Default Value: 
	Method: SetKeyValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760960
		Ram Offset 0x183761560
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
		File Offset 0x037607C0
		Ram Offset 0x1837613c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchGameTags
			Type: System.String
			Default Value: 
	Method: SetGameData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760480
		Ram Offset 0x183761080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchGameData
			Type: System.String
			Default Value: 
	Method: SetAdvertiseServerActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03760240
		Ram Offset 0x183760e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bActive
			Type: System.Boolean
			Default Value: 
	Method: BeginAuthSession:
		Accessibility: Public
		Return Type: Steamworks.EBeginAuthSessionResult
		File Offset 0x0375FCB0
		Ram Offset 0x1837608b0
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
		File Offset 0x0375FE60
		Ram Offset 0x183760a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: CancelAuthTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0375FDA0
		Ram Offset 0x1837609a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hAuthTicket
			Type: Steamworks.HAuthTicket
			Default Value: 
	Method: UserHasLicenseForApp:
		Accessibility: Public
		Return Type: Steamworks.EUserHasLicenseForAppResult
		File Offset 0x03761410
		Ram Offset 0x183762010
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
		File Offset 0x0375FF20
		Ram Offset 0x183760b20
		Virtual Method Slot: 65535

	Method: BUpdateUserData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375FAE0
		Ram Offset 0x1837606e0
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