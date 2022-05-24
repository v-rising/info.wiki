Type: SteamGameServer


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetProduct(System.String pszProduct)
		ulong local2 = 0
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pszProduct) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F1D3A4
            endif

		    INSN_184F1D3A4:

		    if (local15 != 0)
                goto INSN_184F1D3D3
            endif
		    return
		endif
        

		INSN_184F1D3D3:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetGameDescription(System.String pszGameDescription)
		ulong local2 = 0
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pszGameDescription) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F1C8F4
            endif

		    INSN_184F1C8F4:

		    if (local15 != 0)
                goto INSN_184F1C923
            endif
		    return
		endif
        

		INSN_184F1C923:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetModDir(System.String pszModDir)
		ulong local2 = 0
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pszModDir) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F1D144
            endif

		    INSN_184F1D144:

		    if (local15 != 0)
                goto INSN_184F1D173
            endif
		    return
		endif
        

		INSN_184F1D173:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetDedicatedServer(System.Boolean bDedicated)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void LogOnAnonymous()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void LogOff()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Boolean BLoggedOn()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		System.Boolean local10 = constant10 != 0
		return local10



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Boolean BSecure()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		System.Boolean local10 = constant10 != 0
		return local10



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static Steamworks.CSteamID GetSteamID()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetMaxPlayerCount(System.Int32 cPlayersMax)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetBotPlayerCount(System.Int32 cBotplayers)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetServerName(System.String pszServerName)
		ulong local2 = 0
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pszServerName) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F1D544
            endif

		    INSN_184F1D544:

		    if (local15 != 0)
                goto INSN_184F1D573
            endif
		    return
		endif
        

		INSN_184F1D573:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetMapName(System.String pszMapName)
		ulong local2 = 0
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pszMapName) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F1CEE4
            endif

		    INSN_184F1CEE4:

		    if (local15 != 0)
                goto INSN_184F1CF13
            endif
		    return
		endif
        

		INSN_184F1CF13:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetPasswordProtected(System.Boolean bPasswordProtected)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetKeyValue(System.String pKey, System.String pValue)
		ulong local3 = 0
		ulong local4 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pKey) //(String str)
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle2 = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle2..ctor(pValue) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if (uTF8StringHandle2 == 0)
                goto INSN_184F1CD4A
            endif

		    uTF8StringHandle2.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if ( == 0)
                goto INSN_184F1CC8C
            endif

		    uTF8StringHandle2.DangerousRelease()

		    INSN_184F1CC8C:

		    if (uTF8StringHandle2 == 0)
                goto INSN_184F1CCD1
            endif

		    INSN_184F1CCD1:

		    if (local18 != 0)
                goto INSN_184F1CD61
            endif

		    if (local27 == 0)
                goto INSN_184F1CCF2
            endif
		    System.UInt32 local29 = local27 - 1

		    if ( != 53)
                goto INSN_184F1CCF2
            endif

		    INSN_184F1CCF2:

		    if (uTF8StringHandle == 0)
                goto INSN_184F1CD17
            endif

		    INSN_184F1CD17:

		    if (local18 != 0)
                goto INSN_184F1CD6C
            endif
		    return
		endif
        

		INSN_184F1CD4A:

		INSN_184F1CD61:

		INSN_184F1CD6C:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetGameTags(System.String pchGameTags)
		ulong local2 = 0
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchGameTags) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F1CA94
            endif

		    INSN_184F1CA94:

		    if (local15 != 0)
                goto INSN_184F1CAC3
            endif
		    return
		endif
        

		INSN_184F1CAC3:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetGameData(System.String pchGameData)
		ulong local2 = 0
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchGameData) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F1C754
            endif

		    INSN_184F1C754:

		    if (local15 != 0)
                goto INSN_184F1C783
            endif
		    return
		endif
        

		INSN_184F1C783:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void SetAdvertiseServerActive(System.Boolean bActive)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static Steamworks.EBeginAuthSessionResult BeginAuthSession(System.Byte[] pAuthTicket, System.Int32 cbAuthTicket, Steamworks.CSteamID steamID)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return constant10



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void EndAuthSession(Steamworks.CSteamID steamID)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Void CancelAuthTicket(Steamworks.HAuthTicket hAuthTicket)
		System.UInt32 local1 = hAuthTicket.m_HAuthTicket
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static Steamworks.EUserHasLicenseForAppResult UserHasLicenseForApp(Steamworks.CSteamID steamID, Steamworks.AppId_t appID)
		System.UInt32 local2 = appID.m_AppId
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return constant10



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static Steamworks.SteamIPAddress_t GetPublicIP()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant10
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServer
	static System.Boolean BUpdateUserData(Steamworks.CSteamID steamIDUser, System.String pchPlayerName, System.UInt32 uScore)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchPlayerName) //(String str)
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            
		    System.Boolean local21 = constant13 != 0

		    if (uTF8StringHandle == 0)
                goto INSN_184F1BDDF
            endif

		    INSN_184F1BDDF:

		    if (local17 != 0)
                goto INSN_184F1BE14
            endif
		    return local21
		endif
        

		INSN_184F1BE14:


