Type: Steamworks.NativeMethods:
	Base Class: 
		System.Object

	Interfaces:

	Method: SteamAPI_Init:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F14940
		Ram Offset 0x184f15b40
		Virtual Method Slot: 65535

	Method: SteamAPI_Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14D00
		Ram Offset 0x184f15f00
		Virtual Method Slot: 65535

	Method: SteamAPI_IsSteamRunning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F149B0
		Ram Offset 0x184f15bb0
		Virtual Method Slot: 65535

	Method: SteamAPI_GetHSteamPipe:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F14860
		Ram Offset 0x184f15a60
		Virtual Method Slot: 65535

	Method: SteamAPI_GetHSteamUser:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F148D0
		Ram Offset 0x184f15ad0
		Virtual Method Slot: 65535

	Method: SteamInternal_CreateInterface:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F15390
		Ram Offset 0x184f16590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ver
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: SteamInternal_FindOrCreateUserInterface:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F15530
		Ram Offset 0x184f16730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 1:
			Name: pszVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: SteamInternal_FindOrCreateGameServerInterface:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F15460
		Ram Offset 0x184f16660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 1:
			Name: pszVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: SteamAPI_ManualDispatch_Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14C10
		Ram Offset 0x184f15e10
		Virtual Method Slot: 65535

	Method: SteamAPI_ManualDispatch_RunFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14C80
		Ram Offset 0x184f15e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
	Method: SteamAPI_ManualDispatch_GetNextCallback:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F14B80
		Ram Offset 0x184f15d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 1:
			Name: pCallbackMsg
			Type: System.IntPtr
			Default Value: 
	Method: SteamAPI_ManualDispatch_FreeLastCallback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14A20
		Ram Offset 0x184f15c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
	Method: SteamAPI_ManualDispatch_GetAPICallResult:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F14AA0
		Ram Offset 0x184f15ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 1:
			Name: hSteamAPICall
			Type: Steamworks.SteamAPICall_t
			Default Value: 
		Parameter 2:
			Name: pCallback
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: cubCallback
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: iCallbackExpected
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: pbFailed
			Type: System.Boolean
			Default Value: 
	Method: SteamGameServer_Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F15320
		Ram Offset 0x184f16520
		Virtual Method Slot: 65535

	Method: SteamGameServer_GetHSteamPipe:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F152B0
		Ram Offset 0x184f164b0
		Virtual Method Slot: 65535

	Method: SteamGameServer_GetHSteamUser:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F0C840
		Ram Offset 0x184f0da40
		Virtual Method Slot: 65535

	Method: SteamInternal_GameServer_Init:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F15600
		Ram Offset 0x184f16800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unIP
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: usPort
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: usGamePort
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: usQueryPort
			Type: System.UInt16
			Default Value: 
		Parameter 4:
			Name: eServerMode
			Type: Steamworks.EServerMode
			Default Value: 
		Parameter 5:
			Name: pchVersionString
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: SteamAPI_SteamNetworkingIPAddr_SetIPv4:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14F80
		Ram Offset 0x184f16180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
		Parameter 1:
			Name: nIP
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: nPort
			Type: System.UInt16
			Default Value: 
	Method: SteamAPI_SteamNetworkingIPAddr_GetIPv4:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F14D70
		Ram Offset 0x184f15f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
	Method: SteamAPI_SteamNetworkingIPAddr_IsEqualTo:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F14E50
		Ram Offset 0x184f16050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
		Parameter 1:
			Name: x
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
	Method: SteamAPI_SteamNetworkingIdentity_SetSteamID:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F151C0
		Ram Offset 0x184f163c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Steamworks.SteamNetworkingIdentity
			Default Value: 
		Parameter 1:
			Name: steamID
			Type: System.UInt64
			Default Value: 
	Method: SteamAPI_SteamNetworkingIdentity_IsEqualTo:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F15070
		Ram Offset 0x184f16270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Steamworks.SteamNetworkingIdentity
			Default Value: 
		Parameter 1:
			Name: x
			Type: Steamworks.SteamNetworkingIdentity
			Default Value: 
	Method: ISteamApps_GetCurrentGameLanguage:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10460
		Ram Offset 0x184f11660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamApps_GetCurrentBetaName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F103C0
		Ram Offset 0x184f115c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pchName
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: cchNameBufferSize
			Type: System.Int32
			Default Value: 
	Method: ISteamApps_BIsAppInstalled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F102B0
		Ram Offset 0x184f114b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: appID
			Type: Steamworks.AppId_t
			Default Value: 
	Method: ISteamApps_GetAppOwner:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04F10340
		Ram Offset 0x184f11540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamApps_GetLaunchCommandLine:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F104E0
		Ram Offset 0x184f116e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pszCommandLine
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: cubCommandLine
			Type: System.Int32
			Default Value: 
	Method: ISteamClient_GetISteamUser:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11A20
		Ram Offset 0x184f12c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamGameServer:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10A30
		Ram Offset 0x184f11c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamFriends:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10760
		Ram Offset 0x184f11960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamUtils:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11B10
		Ram Offset 0x184f12d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 2:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamMatchmaking:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10FD0
		Ram Offset 0x184f121d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamMatchmakingServers:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10EE0
		Ram Offset 0x184f120e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamUserStats:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11930
		Ram Offset 0x184f12b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamGameServerStats:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10940
		Ram Offset 0x184f11b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamApps:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10670
		Ram Offset 0x184f11870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamNetworking:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F112A0
		Ram Offset 0x184f124a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamRemoteStorage:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11660
		Ram Offset 0x184f12860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamScreenshots:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11750
		Ram Offset 0x184f12950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamGameSearch:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10850
		Ram Offset 0x184f11a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamHTTP:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10C10
		Ram Offset 0x184f11e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamUGC:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11840
		Ram Offset 0x184f12a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamAppList:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10580
		Ram Offset 0x184f11780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamMusic:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F111B0
		Ram Offset 0x184f123b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamMusicRemote:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F110C0
		Ram Offset 0x184f122c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamHTMLSurface:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10B20
		Ram Offset 0x184f11d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamInventory:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10DF0
		Ram Offset 0x184f11ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamVideo:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11BF0
		Ram Offset 0x184f12df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamParentalSettings:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11390
		Ram Offset 0x184f12590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamuser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamInput:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F10D00
		Ram Offset 0x184f11f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamParties:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11480
		Ram Offset 0x184f12680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamClient_GetISteamRemotePlay:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11570
		Ram Offset 0x184f12770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSteamUser
			Type: Steamworks.HSteamUser
			Default Value: 
		Parameter 2:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
		Parameter 3:
			Name: pchVersion
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamFriends_GetPersonaName:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F12000
		Ram Offset 0x184f13200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamFriends_GetFriendCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F11E00
		Ram Offset 0x184f13000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: iFriendFlags
			Type: Steamworks.EFriendFlags
			Default Value: 
	Method: ISteamFriends_GetFriendByIndex:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04F11D60
		Ram Offset 0x184f12f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: iFriend
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: iFriendFlags
			Type: Steamworks.EFriendFlags
			Default Value: 
	Method: ISteamFriends_GetFriendPersonaName:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11E90
		Ram Offset 0x184f13090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: steamIDFriend
			Type: Steamworks.CSteamID
			Default Value: 
	Method: ISteamFriends_SetRichPresence:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F12080
		Ram Offset 0x184f13280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pchKey
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
		Parameter 2:
			Name: pchValue
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamFriends_ClearRichPresence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F11CE0
		Ram Offset 0x184f12ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamFriends_GetFriendRichPresence:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F11F20
		Ram Offset 0x184f13120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: steamIDFriend
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 2:
			Name: pchKey
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetProduct:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12FB0
		Ram Offset 0x184f141b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pszProduct
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetGameDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12A20
		Ram Offset 0x184f13c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pszGameDescription
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetModDir:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12E50
		Ram Offset 0x184f14050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pszModDir
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetDedicatedServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F128C0
		Ram Offset 0x184f13ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: bDedicated
			Type: System.Boolean
			Default Value: 
	Method: ISteamGameServer_LogOnAnonymous:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12720
		Ram Offset 0x184f13920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_LogOff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F126A0
		Ram Offset 0x184f138a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_BLoggedOn:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F121C0
		Ram Offset 0x184f133c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_BSecure:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F12240
		Ram Offset 0x184f13440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_GetSteamID:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04F12620
		Ram Offset 0x184f13820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_SetMaxPlayerCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12DC0
		Ram Offset 0x184f13fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: cPlayersMax
			Type: System.Int32
			Default Value: 
	Method: ISteamGameServer_SetBotPlayerCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12830
		Ram Offset 0x184f13a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: cBotplayers
			Type: System.Int32
			Default Value: 
	Method: ISteamGameServer_SetServerName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F13080
		Ram Offset 0x184f14280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pszServerName
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetMapName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12CF0
		Ram Offset 0x184f13ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pszMapName
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetPasswordProtected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12F20
		Ram Offset 0x184f14120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: bPasswordProtected
			Type: System.Boolean
			Default Value: 
	Method: ISteamGameServer_SetKeyValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12BC0
		Ram Offset 0x184f13dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pKey
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
		Parameter 2:
			Name: pValue
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetGameTags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12AF0
		Ram Offset 0x184f13cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pchGameTags
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetGameData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12950
		Ram Offset 0x184f13b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pchGameData
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: ISteamGameServer_SetAdvertiseServerActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F127A0
		Ram Offset 0x184f139a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: bActive
			Type: System.Boolean
			Default Value: 
	Method: ISteamGameServer_BeginAuthSession:
		Accessibility: Public
		Return Type: Steamworks.EBeginAuthSessionResult
		File Offset 0x04F123B0
		Ram Offset 0x184f135b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pAuthTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: cbAuthTicket
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: ISteamGameServer_EndAuthSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F124F0
		Ram Offset 0x184f136f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: ISteamGameServer_CancelAuthTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F12460
		Ram Offset 0x184f13660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hAuthTicket
			Type: Steamworks.HAuthTicket
			Default Value: 
	Method: ISteamGameServer_UserHasLicenseForApp:
		Accessibility: Public
		Return Type: Steamworks.EUserHasLicenseForAppResult
		File Offset 0x04F13150
		Ram Offset 0x184f14350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 2:
			Name: appID
			Type: Steamworks.AppId_t
			Default Value: 
	Method: ISteamGameServer_GetPublicIP:
		Accessibility: Public
		Return Type: Steamworks.SteamIPAddress_t
		File Offset 0x04F12580
		Ram Offset 0x184f13780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_BUpdateUserData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F122C0
		Ram Offset 0x184f134c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: steamIDUser
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 2:
			Name: pchPlayerName
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
		Parameter 3:
			Name: uScore
			Type: System.UInt32
			Default Value: 
	Method: ISteamMatchmakingServers_RequestInternetServerList:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F13610
		Ram Offset 0x184f14810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: iApp
			Type: Steamworks.AppId_t
			Default Value: 
		Parameter 2:
			Name: ppchFilters
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: nFilters
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: pRequestServersResponse
			Type: System.IntPtr
			Default Value: 
	Method: ISteamMatchmakingServers_RequestLANServerList:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F136C0
		Ram Offset 0x184f148c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: iApp
			Type: Steamworks.AppId_t
			Default Value: 
		Parameter 2:
			Name: pRequestServersResponse
			Type: System.IntPtr
			Default Value: 
	Method: ISteamMatchmakingServers_ReleaseRequest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F13580
		Ram Offset 0x184f14780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hServerListRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: ISteamMatchmakingServers_GetServerDetails:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x04F133A0
		Ram Offset 0x184f145a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
		Parameter 2:
			Name: iServer
			Type: System.Int32
			Default Value: 
	Method: ISteamMatchmakingServers_CancelQuery:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F131F0
		Ram Offset 0x184f143f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: ISteamMatchmakingServers_IsRefreshing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F13440
		Ram Offset 0x184f14640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: ISteamMatchmakingServers_GetServerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F13310
		Ram Offset 0x184f14510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hRequest
			Type: Steamworks.HServerListRequest
			Default Value: 
	Method: ISteamMatchmakingServers_PingServer:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F134D0
		Ram Offset 0x184f146d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: unIP
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: usPort
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: pRequestServersResponse
			Type: System.IntPtr
			Default Value: 
	Method: ISteamMatchmakingServers_ServerRules:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F13760
		Ram Offset 0x184f14960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: unIP
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: usPort
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: pRequestServersResponse
			Type: System.IntPtr
			Default Value: 
	Method: ISteamMatchmakingServers_CancelServerQuery:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F13280
		Ram Offset 0x184f14480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hServerQuery
			Type: Steamworks.HServerQuery
			Default Value: 
	Method: ISteamNetworkingSockets_CreateListenSocketIP:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F13DB0
		Ram Offset 0x184f14fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: localAddress
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
		Parameter 2:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: ISteamNetworkingSockets_ConnectByIPAddress:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F13AD0
		Ram Offset 0x184f14cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: address
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
		Parameter 2:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: ISteamNetworkingSockets_CreateListenSocketP2P:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F13F70
		Ram Offset 0x184f15170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: nLocalVirtualPort
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: ISteamNetworkingSockets_ConnectP2P:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F13BE0
		Ram Offset 0x184f14de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: identityRemote
			Type: Steamworks.SteamNetworkingIdentity
			Default Value: 
		Parameter 2:
			Name: nRemoteVirtualPort
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: ISteamNetworkingSockets_AcceptConnection:
		Accessibility: Public
		Return Type: Steamworks.EResult
		File Offset 0x04F13810
		Ram Offset 0x184f14a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hConn
			Type: Steamworks.HSteamNetConnection
			Default Value: 
	Method: ISteamNetworkingSockets_CloseConnection:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F13930
		Ram Offset 0x184f14b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hPeer
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 2:
			Name: nReason
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pszDebug
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
		Parameter 4:
			Name: bEnableLinger
			Type: System.Boolean
			Default Value: 
	Method: ISteamNetworkingSockets_CloseListenSocket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F13A40
		Ram Offset 0x184f14c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hSocket
			Type: Steamworks.HSteamListenSocket
			Default Value: 
	Method: ISteamNetworkingSockets_CreateHostedDedicatedServerListenSocket:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F13D00
		Ram Offset 0x184f14f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: nLocalVirtualPort
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: ISteamNetworkingSockets_BeginAsyncRequestFakeIP:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F138A0
		Ram Offset 0x184f14aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: nNumPorts
			Type: System.Int32
			Default Value: 
	Method: ISteamNetworkingSockets_GetFakeIP:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14020
		Ram Offset 0x184f15220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: idxFirstPort
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pInfo
			Type: Steamworks.SteamNetworkingFakeIPResult_t
			Default Value: 
	Method: ISteamNetworkingSockets_CreateListenSocketP2PFakeIP:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F13EC0
		Ram Offset 0x184f150c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: idxFakePort
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: nOptions
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pOptions
			Type: Steamworks.SteamNetworkingConfigValue_t[]
			Default Value: 
	Method: ISteamNetworkingUtils_InitRelayNetworkAccess:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14210
		Ram Offset 0x184f15410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamUser_GetSteamID:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04F14490
		Ram Offset 0x184f15690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamUser_GetAuthSessionTicket:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F14320
		Ram Offset 0x184f15520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: cbMaxTicket
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pcbTicket
			Type: System.UInt32
			Default Value: 
	Method: ISteamUser_CancelAuthTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14290
		Ram Offset 0x184f15490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hAuthTicket
			Type: Steamworks.HAuthTicket
			Default Value: 
	Method: ISteamUser_RequestEncryptedAppTicket:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04F14510
		Ram Offset 0x184f15710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pDataToInclude
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: cbDataToInclude
			Type: System.Int32
			Default Value: 
	Method: ISteamUser_GetEncryptedAppTicket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F143D0
		Ram Offset 0x184f155d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: cbMaxTicket
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: pcbTicket
			Type: System.UInt32
			Default Value: 
	Method: ISteamUtils_GetAppID:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F146C0
		Ram Offset 0x184f158c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamUtils_SetOverlayNotificationPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F147D0
		Ram Offset 0x184f159d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: eNotificationPosition
			Type: Steamworks.ENotificationPosition
			Default Value: 
	Method: ISteamUtils_InitFilterText:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F14740
		Ram Offset 0x184f15940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: unFilterOptions
			Type: System.UInt32
			Default Value: 
	Method: ISteamUtils_FilterText:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F145B0
		Ram Offset 0x184f157b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: eContext
			Type: Steamworks.ETextFilteringContext
			Default Value: 
		Parameter 2:
			Name: sourceSteamID
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 3:
			Name: pchInputMessage
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
		Parameter 4:
			Name: pchOutFilteredText
			Type: System.IntPtr
			Default Value: 
		Parameter 5:
			Name: nByteSizeOutFilteredText
			Type: System.UInt32
			Default Value: 