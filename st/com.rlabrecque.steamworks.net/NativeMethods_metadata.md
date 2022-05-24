Type: Steamworks.NativeMethods:
	Base Class: 
		System.Object

	Interfaces:

	Method: SteamAPI_Init:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037599D0
		Ram Offset 0x18375a5d0
		Virtual Method Slot: 65535

	Method: SteamAPI_Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03759D90
		Ram Offset 0x18375a990
		Virtual Method Slot: 65535

	Method: SteamAPI_IsSteamRunning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03759A40
		Ram Offset 0x18375a640
		Virtual Method Slot: 65535

	Method: SteamAPI_GetHSteamPipe:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x037598F0
		Ram Offset 0x18375a4f0
		Virtual Method Slot: 65535

	Method: SteamAPI_GetHSteamUser:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03759960
		Ram Offset 0x18375a560
		Virtual Method Slot: 65535

	Method: SteamInternal_CreateInterface:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x0375A420
		Ram Offset 0x18375b020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ver
			Type: Steamworks.InteropHelp/UTF8StringHandle
			Default Value: 
	Method: SteamInternal_FindOrCreateUserInterface:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x0375A5C0
		Ram Offset 0x18375b1c0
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
		File Offset 0x0375A4F0
		Ram Offset 0x18375b0f0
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
		File Offset 0x03759CA0
		Ram Offset 0x18375a8a0
		Virtual Method Slot: 65535

	Method: SteamAPI_ManualDispatch_RunFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03759D10
		Ram Offset 0x18375a910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
	Method: SteamAPI_ManualDispatch_GetNextCallback:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03759C10
		Ram Offset 0x18375a810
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
		File Offset 0x03759AB0
		Ram Offset 0x18375a6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hSteamPipe
			Type: Steamworks.HSteamPipe
			Default Value: 
	Method: SteamAPI_ManualDispatch_GetAPICallResult:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03759B30
		Ram Offset 0x18375a730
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
		File Offset 0x0375A3B0
		Ram Offset 0x18375afb0
		Virtual Method Slot: 65535

	Method: SteamGameServer_GetHSteamPipe:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0375A340
		Ram Offset 0x18375af40
		Virtual Method Slot: 65535

	Method: SteamGameServer_GetHSteamUser:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x037518D0
		Ram Offset 0x1837524d0
		Virtual Method Slot: 65535

	Method: SteamInternal_GameServer_Init:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375A690
		Ram Offset 0x18375b290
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
		File Offset 0x0375A010
		Ram Offset 0x18375ac10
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
		File Offset 0x03759E00
		Ram Offset 0x18375aa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 
	Method: SteamAPI_SteamNetworkingIPAddr_IsEqualTo:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03759EE0
		Ram Offset 0x18375aae0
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
		File Offset 0x0375A250
		Ram Offset 0x18375ae50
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
		File Offset 0x0375A100
		Ram Offset 0x18375ad00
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
		File Offset 0x037554F0
		Ram Offset 0x1837560f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamApps_GetCurrentBetaName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03755450
		Ram Offset 0x183756050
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
		File Offset 0x03755340
		Ram Offset 0x183755f40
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
		File Offset 0x037553D0
		Ram Offset 0x183755fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamApps_GetLaunchCommandLine:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03755570
		Ram Offset 0x183756170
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
		File Offset 0x03756AB0
		Ram Offset 0x1837576b0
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
		File Offset 0x03755AC0
		Ram Offset 0x1837566c0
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
		File Offset 0x037557F0
		Ram Offset 0x1837563f0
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
		File Offset 0x03756BA0
		Ram Offset 0x1837577a0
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
		File Offset 0x03756060
		Ram Offset 0x183756c60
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
		File Offset 0x03755F70
		Ram Offset 0x183756b70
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
		File Offset 0x037569C0
		Ram Offset 0x1837575c0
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
		File Offset 0x037559D0
		Ram Offset 0x1837565d0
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
		File Offset 0x03755700
		Ram Offset 0x183756300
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
		File Offset 0x03756330
		Ram Offset 0x183756f30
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
		File Offset 0x037566F0
		Ram Offset 0x1837572f0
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
		File Offset 0x037567E0
		Ram Offset 0x1837573e0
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
		File Offset 0x037558E0
		Ram Offset 0x1837564e0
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
		File Offset 0x03755CA0
		Ram Offset 0x1837568a0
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
		File Offset 0x037568D0
		Ram Offset 0x1837574d0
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
		File Offset 0x03755610
		Ram Offset 0x183756210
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
		File Offset 0x03756240
		Ram Offset 0x183756e40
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
		File Offset 0x03756150
		Ram Offset 0x183756d50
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
		File Offset 0x03755BB0
		Ram Offset 0x1837567b0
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
		File Offset 0x03755E80
		Ram Offset 0x183756a80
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
		File Offset 0x03756C80
		Ram Offset 0x183757880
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
		File Offset 0x03756420
		Ram Offset 0x183757020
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
		File Offset 0x03755D90
		Ram Offset 0x183756990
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
		File Offset 0x03756510
		Ram Offset 0x183757110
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
		File Offset 0x03756600
		Ram Offset 0x183757200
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
		File Offset 0x03757090
		Ram Offset 0x183757c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamFriends_GetFriendCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03756E90
		Ram Offset 0x183757a90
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
		File Offset 0x03756DF0
		Ram Offset 0x1837579f0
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
		File Offset 0x03756F20
		Ram Offset 0x183757b20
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
		File Offset 0x03757110
		Ram Offset 0x183757d10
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
		File Offset 0x03756D70
		Ram Offset 0x183757970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamFriends_GetFriendRichPresence:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x03756FB0
		Ram Offset 0x183757bb0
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
		File Offset 0x03758040
		Ram Offset 0x183758c40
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
		File Offset 0x03757AB0
		Ram Offset 0x1837586b0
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
		File Offset 0x03757EE0
		Ram Offset 0x183758ae0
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
		File Offset 0x03757950
		Ram Offset 0x183758550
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
		File Offset 0x037577B0
		Ram Offset 0x1837583b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_LogOff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03757730
		Ram Offset 0x183758330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_BLoggedOn:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03757250
		Ram Offset 0x183757e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_BSecure:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037572D0
		Ram Offset 0x183757ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_GetSteamID:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x037576B0
		Ram Offset 0x1837582b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_SetMaxPlayerCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03757E50
		Ram Offset 0x183758a50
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
		File Offset 0x037578C0
		Ram Offset 0x1837584c0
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
		File Offset 0x03758110
		Ram Offset 0x183758d10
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
		File Offset 0x03757D80
		Ram Offset 0x183758980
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
		File Offset 0x03757FB0
		Ram Offset 0x183758bb0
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
		File Offset 0x03757C50
		Ram Offset 0x183758850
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
		File Offset 0x03757B80
		Ram Offset 0x183758780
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
		File Offset 0x037579E0
		Ram Offset 0x1837585e0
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
		File Offset 0x03757830
		Ram Offset 0x183758430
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
		File Offset 0x03757440
		Ram Offset 0x183758040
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
		File Offset 0x03757580
		Ram Offset 0x183758180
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
		File Offset 0x037574F0
		Ram Offset 0x1837580f0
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
		File Offset 0x037581E0
		Ram Offset 0x183758de0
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
		File Offset 0x03757610
		Ram Offset 0x183758210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamGameServer_BUpdateUserData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03757350
		Ram Offset 0x183757f50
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
		File Offset 0x037586A0
		Ram Offset 0x1837592a0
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
		File Offset 0x03758750
		Ram Offset 0x183759350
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
		File Offset 0x03758610
		Ram Offset 0x183759210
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
		File Offset 0x03758430
		Ram Offset 0x183759030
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
		File Offset 0x03758280
		Ram Offset 0x183758e80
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
		File Offset 0x037584D0
		Ram Offset 0x1837590d0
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
		File Offset 0x037583A0
		Ram Offset 0x183758fa0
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
		File Offset 0x03758560
		Ram Offset 0x183759160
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
		File Offset 0x037587F0
		Ram Offset 0x1837593f0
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
		File Offset 0x03758310
		Ram Offset 0x183758f10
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
		File Offset 0x03758E40
		Ram Offset 0x183759a40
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
		File Offset 0x03758B60
		Ram Offset 0x183759760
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
		File Offset 0x03759000
		Ram Offset 0x183759c00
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
		File Offset 0x03758C70
		Ram Offset 0x183759870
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
		File Offset 0x037588A0
		Ram Offset 0x1837594a0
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
		File Offset 0x037589C0
		Ram Offset 0x1837595c0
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
		File Offset 0x03758AD0
		Ram Offset 0x1837596d0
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
		File Offset 0x03758D90
		Ram Offset 0x183759990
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
		File Offset 0x03758930
		Ram Offset 0x183759530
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
		File Offset 0x037590B0
		Ram Offset 0x183759cb0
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
		File Offset 0x03758F50
		Ram Offset 0x183759b50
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
		File Offset 0x037592A0
		Ram Offset 0x183759ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamUser_GetSteamID:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x03759520
		Ram Offset 0x18375a120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamUser_GetAuthSessionTicket:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x037593B0
		Ram Offset 0x183759fb0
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
		File Offset 0x03759320
		Ram Offset 0x183759f20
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
		File Offset 0x037595A0
		Ram Offset 0x18375a1a0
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
		File Offset 0x03759460
		Ram Offset 0x18375a060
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
		File Offset 0x03759750
		Ram Offset 0x18375a350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instancePtr
			Type: System.IntPtr
			Default Value: 
	Method: ISteamUtils_SetOverlayNotificationPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03759860
		Ram Offset 0x18375a460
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
		File Offset 0x037597D0
		Ram Offset 0x18375a3d0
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
		File Offset 0x03759640
		Ram Offset 0x18375a240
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