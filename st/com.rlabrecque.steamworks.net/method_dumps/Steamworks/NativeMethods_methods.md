Type: NativeMethods


	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean SteamAPI_Init()
		System.Boolean local7 = constant5 != 0
		return local7



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void SteamAPI_Shutdown()
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean SteamAPI_IsSteamRunning()
		System.Boolean local7 = constant5 != 0
		return local7



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 SteamAPI_GetHSteamPipe()
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 SteamAPI_GetHSteamUser()
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr SteamInternal_CreateInterface(Steamworks.InteropHelp/UTF8StringHandle ver)

		if (ver != 0)

		    ver.DangerousAddRef()

		    if ( != 0)

		        ver.DangerousRelease()
		    endif
            
		    return constant5
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr SteamInternal_FindOrCreateUserInterface(Steamworks.HSteamUser hSteamUser, Steamworks.InteropHelp/UTF8StringHandle pszVersion)
		System.Int32 local2 = hSteamUser.m_HSteamUser

		if (pszVersion != 0)

		    pszVersion.DangerousAddRef()

		    if ( != 0)

		        pszVersion.DangerousRelease()
		    endif
            
		    return constant5
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr SteamInternal_FindOrCreateGameServerInterface(Steamworks.HSteamUser hSteamUser, Steamworks.InteropHelp/UTF8StringHandle pszVersion)
		System.Int32 local2 = hSteamUser.m_HSteamUser

		if (pszVersion != 0)

		    pszVersion.DangerousAddRef()

		    if ( != 0)

		        pszVersion.DangerousRelease()
		    endif
            
		    return constant5
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void SteamAPI_ManualDispatch_Init()
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void SteamAPI_ManualDispatch_RunFrame(Steamworks.HSteamPipe hSteamPipe)
		System.Int32 local1 = hSteamPipe.m_HSteamPipe
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean SteamAPI_ManualDispatch_GetNextCallback(Steamworks.HSteamPipe hSteamPipe, System.IntPtr pCallbackMsg)
		System.Int32 local2 = hSteamPipe.m_HSteamPipe
		System.Boolean local11 = constant5 != 0
		return local11



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void SteamAPI_ManualDispatch_FreeLastCallback(Steamworks.HSteamPipe hSteamPipe)
		System.Int32 local1 = hSteamPipe.m_HSteamPipe
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean SteamAPI_ManualDispatch_GetAPICallResult(Steamworks.HSteamPipe hSteamPipe, Steamworks.SteamAPICall_t hSteamAPICall, System.IntPtr pCallback, System.Int32 cubCallback, System.Int32 iCallbackExpected, System.Boolean& pbFailed)
		System.Int32 local6 = hSteamPipe.m_HSteamPipe
		. = 11
		. = 40
		System.Boolean local14 =  != 0
		System.Boolean local15 = constant4 != 0
		return local15



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void SteamGameServer_Shutdown()
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 SteamGameServer_GetHSteamPipe()
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 SteamGameServer_GetHSteamUser()
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean SteamInternal_GameServer_Init(System.UInt32 unIP, System.UInt16 usPort, System.UInt16 usGamePort, System.UInt16 usQueryPort, Steamworks.EServerMode eServerMode, Steamworks.InteropHelp/UTF8StringHandle pchVersionString)
		. = 11
		. = 29

		if (constant5 != 0)

		    .DangerousAddRef()

		    if ( != 0)

		        .DangerousRelease()
		    endif
            
		    System.Boolean local15 = constant8 != 0
		    return local15
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void SteamAPI_SteamNetworkingIPAddr_SetIPv4(Steamworks.SteamNetworkingIPAddr& self, System.UInt32 nIP, System.UInt16 nPort)
		. = 11
		. = 38
		ulong local7 = 0
		ulong local8 = 0
		self.m_ipv6 = local8
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 SteamAPI_SteamNetworkingIPAddr_GetIPv4(Steamworks.SteamNetworkingIPAddr& self)
		ulong local9 = 0
		ulong local10 = 0
		self.m_ipv6 = local10
		return local9



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean SteamAPI_SteamNetworkingIPAddr_IsEqualTo(Steamworks.SteamNetworkingIPAddr& self, Steamworks.SteamNetworkingIPAddr& x)
		ulong local3 = 0
		self.m_ipv6 = 
		x.m_ipv6 = 
		System.Boolean local8 = local3 != 0
		return local8



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void SteamAPI_SteamNetworkingIdentity_SetSteamID(Steamworks.SteamNetworkingIdentity& self, System.UInt64 steamID)
		ulong local11 = 0
		self.m_eType = local11
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean SteamAPI_SteamNetworkingIdentity_IsEqualTo(Steamworks.SteamNetworkingIdentity& self, Steamworks.SteamNetworkingIdentity& x)
		ulong local12 = 0
		self.m_eType = local12
		ulong local14 = 0
		x.m_eType = local14
		System.Boolean local16 = constant6 != 0
		return local16



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamApps_GetCurrentGameLanguage(System.IntPtr instancePtr)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamApps_GetCurrentBetaName(System.IntPtr instancePtr, System.IntPtr pchName, System.Int32 cchNameBufferSize)
		. = 11
		. = 38
		System.Boolean local7 = constant4 != 0
		return local7



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamApps_BIsAppInstalled(System.IntPtr instancePtr, Steamworks.AppId_t appID)
		System.UInt32 local2 = appID.m_AppId
		System.Boolean local11 = constant5 != 0
		return local11



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt64 ISteamApps_GetAppOwner(System.IntPtr instancePtr)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 ISteamApps_GetLaunchCommandLine(System.IntPtr instancePtr, System.IntPtr pszCommandLine, System.Int32 cubCommandLine)
		. = 11
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamUser(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 35

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamGameServer(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 41

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamFriends(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 38

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamUtils(System.IntPtr instancePtr, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		. = 11
		. = 36

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamMatchmaking(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 42

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamMatchmakingServers(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 49

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamUserStats(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 40

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamGameServerStats(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 46

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamApps(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 35

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamNetworking(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 41

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamRemoteStorage(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 44

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamScreenshots(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 42

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamGameSearch(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 41

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamHTTP(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 35

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamUGC(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 34

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamAppList(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 38

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamMusic(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 36

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamMusicRemote(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 42

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamHTMLSurface(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 42

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamInventory(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 40

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamVideo(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 36

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamParentalSettings(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		. = 11
		. = 47

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamInput(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 36

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamParties(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 38

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamClient_GetISteamRemotePlay(System.IntPtr instancePtr, Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, Steamworks.InteropHelp/UTF8StringHandle pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		. = 11
		. = 41

		if (pchVersion != 0)

		    pchVersion.DangerousAddRef()

		    if ( != 0)

		        pchVersion.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamFriends_GetPersonaName(System.IntPtr instancePtr)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 ISteamFriends_GetFriendCount(System.IntPtr instancePtr, Steamworks.EFriendFlags iFriendFlags)
		System.Int32 local2 = iFriendFlags.value__
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt64 ISteamFriends_GetFriendByIndex(System.IntPtr instancePtr, System.Int32 iFriend, Steamworks.EFriendFlags iFriendFlags)
		System.Int32 local3 = iFriendFlags.value__
		. = 11
		. = 39
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamFriends_GetFriendPersonaName(System.IntPtr instancePtr, Steamworks.CSteamID steamIDFriend)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamFriends_SetRichPresence(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pchKey, Steamworks.InteropHelp/UTF8StringHandle pchValue)
		. = 11
		. = 38

		if (pchKey != 0)

		    pchKey.DangerousAddRef()

		    if (pchValue == 0)
                goto INSN_183757E30
            endif

		    pchValue.DangerousAddRef()

		    if ( != 0)

		        pchKey.DangerousRelease()
		    endif
            

		    if ( == 0)
                goto INSN_183757DFC
            endif

		    pchValue.DangerousRelease()

		    INSN_183757DFC:
		    System.Boolean local15 = constant4 != 0
		    return local15
		endif
        

		INSN_183757E30:



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamFriends_ClearRichPresence(System.IntPtr instancePtr)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamFriends_GetFriendRichPresence(System.IntPtr instancePtr, Steamworks.CSteamID steamIDFriend, Steamworks.InteropHelp/UTF8StringHandle pchKey)
		. = 11
		. = 44

		if (pchKey != 0)

		    pchKey.DangerousAddRef()

		    if ( != 0)

		        pchKey.DangerousRelease()
		    endif
            
		    return constant4
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetProduct(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pszProduct)

		if (pszProduct != 0)

		    pszProduct.DangerousAddRef()

		    if ( != 0)

		        pszProduct.DangerousRelease()
		    endif
            
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetGameDescription(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pszGameDescription)

		if (pszGameDescription != 0)

		    pszGameDescription.DangerousAddRef()

		    if ( != 0)

		        pszGameDescription.DangerousRelease()
		    endif
            
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetModDir(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pszModDir)

		if (pszModDir != 0)

		    pszModDir.DangerousAddRef()

		    if ( != 0)

		        pszModDir.DangerousRelease()
		    endif
            
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetDedicatedServer(System.IntPtr instancePtr, System.Boolean bDedicated)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_LogOnAnonymous(System.IntPtr instancePtr)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_LogOff(System.IntPtr instancePtr)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamGameServer_BLoggedOn(System.IntPtr instancePtr)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamGameServer_BSecure(System.IntPtr instancePtr)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt64 ISteamGameServer_GetSteamID(System.IntPtr instancePtr)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetMaxPlayerCount(System.IntPtr instancePtr, System.Int32 cPlayersMax)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetBotPlayerCount(System.IntPtr instancePtr, System.Int32 cBotplayers)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetServerName(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pszServerName)

		if (pszServerName != 0)

		    pszServerName.DangerousAddRef()

		    if ( != 0)

		        pszServerName.DangerousRelease()
		    endif
            
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetMapName(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pszMapName)

		if (pszMapName != 0)

		    pszMapName.DangerousAddRef()

		    if ( != 0)

		        pszMapName.DangerousRelease()
		    endif
            
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetPasswordProtected(System.IntPtr instancePtr, System.Boolean bPasswordProtected)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetKeyValue(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pKey, Steamworks.InteropHelp/UTF8StringHandle pValue)
		. = 11
		. = 37

		if (pKey != 0)

		    pKey.DangerousAddRef()

		    if (pValue == 0)
                goto INSN_183758967
            endif

		    pValue.DangerousAddRef()

		    if ( != 0)

		        pKey.DangerousRelease()
		    endif
            

		    if ( == 0)
                goto INSN_183758939
            endif

		    pValue.DangerousRelease()

		    INSN_183758939:
		    return
		endif
        

		INSN_183758967:



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetGameTags(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pchGameTags)

		if (pchGameTags != 0)

		    pchGameTags.DangerousAddRef()

		    if ( != 0)

		        pchGameTags.DangerousRelease()
		    endif
            
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetGameData(System.IntPtr instancePtr, Steamworks.InteropHelp/UTF8StringHandle pchGameData)

		if (pchGameData != 0)

		    pchGameData.DangerousAddRef()

		    if ( != 0)

		        pchGameData.DangerousRelease()
		    endif
            
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_SetAdvertiseServerActive(System.IntPtr instancePtr, System.Boolean bActive)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static Steamworks.EBeginAuthSessionResult ISteamGameServer_BeginAuthSession(System.IntPtr instancePtr, System.Byte[] pAuthTicket, System.Int32 cbAuthTicket, Steamworks.CSteamID steamID)
		. = 11
		. = 42
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_EndAuthSession(System.IntPtr instancePtr, Steamworks.CSteamID steamID)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamGameServer_CancelAuthTicket(System.IntPtr instancePtr, Steamworks.HAuthTicket hAuthTicket)
		System.UInt32 local2 = hAuthTicket.m_HAuthTicket
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static Steamworks.EUserHasLicenseForAppResult ISteamGameServer_UserHasLicenseForApp(System.IntPtr instancePtr, Steamworks.CSteamID steamID, Steamworks.AppId_t appID)
		System.UInt32 local3 = appID.m_AppId
		. = 11
		. = 46
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static Steamworks.SteamIPAddress_t ISteamGameServer_GetPublicIP(System.IntPtr instancePtr)
		instancePtr.m_value = 
		instancePtr. = constant5
		return instancePtr



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamGameServer_BUpdateUserData(System.IntPtr instancePtr, Steamworks.CSteamID steamIDUser, Steamworks.InteropHelp/UTF8StringHandle pchPlayerName, System.UInt32 uScore)
		. = 11
		. = 41

		if (pchPlayerName != 0)

		    pchPlayerName.DangerousAddRef()

		    if ( != 0)

		        pchPlayerName.DangerousRelease()
		    endif
            
		    System.Boolean local12 = constant4 != 0
		    return local12
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamMatchmakingServers_RequestInternetServerList(System.IntPtr instancePtr, Steamworks.AppId_t iApp, System.IntPtr ppchFilters, System.UInt32 nFilters, System.IntPtr pRequestServersResponse)
		System.UInt32 local5 = iApp.m_AppId
		. = 11
		. = 59
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamMatchmakingServers_RequestLANServerList(System.IntPtr instancePtr, Steamworks.AppId_t iApp, System.IntPtr pRequestServersResponse)
		System.UInt32 local3 = iApp.m_AppId
		. = 11
		. = 54
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamMatchmakingServers_ReleaseRequest(System.IntPtr instancePtr, Steamworks.HServerListRequest hServerListRequest)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.IntPtr ISteamMatchmakingServers_GetServerDetails(System.IntPtr instancePtr, Steamworks.HServerListRequest hRequest, System.Int32 iServer)
		. = 11
		. = 50
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamMatchmakingServers_CancelQuery(System.IntPtr instancePtr, Steamworks.HServerListRequest hRequest)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamMatchmakingServers_IsRefreshing(System.IntPtr instancePtr, Steamworks.HServerListRequest hRequest)
		System.Boolean local10 = constant5 != 0
		return local10



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 ISteamMatchmakingServers_GetServerCount(System.IntPtr instancePtr, Steamworks.HServerListRequest hRequest)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 ISteamMatchmakingServers_PingServer(System.IntPtr instancePtr, System.UInt32 unIP, System.UInt16 usPort, System.IntPtr pRequestServersResponse)
		. = 11
		. = 44
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 ISteamMatchmakingServers_ServerRules(System.IntPtr instancePtr, System.UInt32 unIP, System.UInt16 usPort, System.IntPtr pRequestServersResponse)
		. = 11
		. = 45
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamMatchmakingServers_CancelServerQuery(System.IntPtr instancePtr, Steamworks.HServerQuery hServerQuery)
		System.Int32 local2 = hServerQuery.m_HServerQuery
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamNetworkingSockets_CreateListenSocketIP(System.IntPtr instancePtr, Steamworks.SteamNetworkingIPAddr& localAddress, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		. = 11
		. = 53
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		localAddress.m_ipv6 = local10
		return local9



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamNetworkingSockets_ConnectByIPAddress(System.IntPtr instancePtr, Steamworks.SteamNetworkingIPAddr& address, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		. = 11
		. = 51
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		address.m_ipv6 = local10
		return local9



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamNetworkingSockets_CreateListenSocketP2P(System.IntPtr instancePtr, System.Int32 nLocalVirtualPort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		. = 11
		. = 54
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamNetworkingSockets_ConnectP2P(System.IntPtr instancePtr, Steamworks.SteamNetworkingIdentity& identityRemote, System.Int32 nRemoteVirtualPort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		ulong local14 = 0
		ulong local15 = 0
		identityRemote.m_eType = local15
		return constant9



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static Steamworks.EResult ISteamNetworkingSockets_AcceptConnection(System.IntPtr instancePtr, Steamworks.HSteamNetConnection hConn)
		System.UInt32 local2 = hConn.m_HSteamNetConnection
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamNetworkingSockets_CloseConnection(System.IntPtr instancePtr, Steamworks.HSteamNetConnection hPeer, System.Int32 nReason, Steamworks.InteropHelp/UTF8StringHandle pszDebug, System.Boolean bEnableLinger)
		System.UInt32 local5 = hPeer.m_HSteamNetConnection
		. = 11
		. = 48

		if (pszDebug != 0)

		    pszDebug.DangerousAddRef()

		    if ( != 0)

		        pszDebug.DangerousRelease()
		    endif
            
		    System.Boolean local15 = constant7 != 0
		    return local15
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamNetworkingSockets_CloseListenSocket(System.IntPtr instancePtr, Steamworks.HSteamListenSocket hSocket)
		System.UInt32 local2 = hSocket.m_HSteamListenSocket
		System.Boolean local11 = constant5 != 0
		return local11



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamNetworkingSockets_CreateHostedDedicatedServerListenSocket(System.IntPtr instancePtr, System.Int32 nLocalVirtualPort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		. = 11
		. = 72
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamNetworkingSockets_BeginAsyncRequestFakeIP(System.IntPtr instancePtr, System.Int32 nNumPorts)
		System.Boolean local10 = constant5 != 0
		return local10



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamNetworkingSockets_GetFakeIP(System.IntPtr instancePtr, System.Int32 idxFirstPort, Steamworks.SteamNetworkingFakeIPResult_t& pInfo)
		ulong local10 = 0
		ulong local12 = 0
		System.UInt16[] local14 = new System.UInt16[8]
		local14[0] = local14
		local14[0] = local14
		local14[0] = local14
		local14[0] = local14
		local14[1] = local14
		local14[1] = local14
		local14[1] = local14
		local14[1] = local14
		pInfo.m_eResult = local11
		pInfo.m_identity.m_reserved = local10
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamNetworkingSockets_CreateListenSocketP2PFakeIP(System.IntPtr instancePtr, System.Int32 idxFakePort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		. = 11
		. = 60
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamNetworkingUtils_InitRelayNetworkAccess(System.IntPtr instancePtr)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt64 ISteamUser_GetSteamID(System.IntPtr instancePtr)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamUser_GetAuthSessionTicket(System.IntPtr instancePtr, System.Byte[] pTicket, System.Int32 cbMaxTicket, System.UInt32& pcbTicket)
		. = 11
		. = 40
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamUser_CancelAuthTicket(System.IntPtr instancePtr, Steamworks.HAuthTicket hAuthTicket)
		System.UInt32 local2 = hAuthTicket.m_HAuthTicket
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt64 ISteamUser_RequestEncryptedAppTicket(System.IntPtr instancePtr, System.Byte[] pDataToInclude, System.Int32 cbDataToInclude)
		. = 11
		. = 45
		return constant4



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamUser_GetEncryptedAppTicket(System.IntPtr instancePtr, System.Byte[] pTicket, System.Int32 cbMaxTicket, System.UInt32& pcbTicket)
		. = 11
		. = 41
		System.Boolean local9 = constant4 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.UInt32 ISteamUtils_GetAppID(System.IntPtr instancePtr)
		return constant5



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Void ISteamUtils_SetOverlayNotificationPosition(System.IntPtr instancePtr, Steamworks.ENotificationPosition eNotificationPosition)
		System.Int32 local2 = eNotificationPosition.value__
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Boolean ISteamUtils_InitFilterText(System.IntPtr instancePtr, System.UInt32 unFilterOptions)
		System.Boolean local10 = constant5 != 0
		return local10



	Generated Pseudocode:

	Declaring Type: Steamworks.NativeMethods
	static System.Int32 ISteamUtils_FilterText(System.IntPtr instancePtr, Steamworks.ETextFilteringContext eContext, Steamworks.CSteamID sourceSteamID, Steamworks.InteropHelp/UTF8StringHandle pchInputMessage, System.IntPtr pchOutFilteredText, System.UInt32 nByteSizeOutFilteredText)
		System.Int32 local6 = eContext.value__
		. = 11
		. = 31

		if (pchInputMessage != 0)

		    pchInputMessage.DangerousAddRef()

		    if ( != 0)

		        pchInputMessage.DangerousRelease()
		    endif
            
		    return constant8
		endif
        


