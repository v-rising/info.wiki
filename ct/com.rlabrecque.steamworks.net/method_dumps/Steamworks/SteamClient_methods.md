Type: SteamClient


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamUser(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F19A98
            endif

		    INSN_184F19A98:

		    if (local18 != 0)
                goto INSN_184F19ACD
            endif
		    return local22
		endif
        

		INSN_184F19ACD:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamFriends(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F17CB8
            endif

		    INSN_184F17CB8:

		    if (local18 != 0)
                goto INSN_184F17CED
            endif
		    return local22
		endif
        

		INSN_184F17CED:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamUtils(Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		ulong local4 = 0
		ulong local5 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamUtils = Steamworks.NativeMethods.ISteamClient_GetISteamUtils()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_184F19BD4
        endif
		return iSteamClient_GetISteamUtils

		INSN_184F19BD4:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamMatchmaking(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F18808
            endif

		    INSN_184F18808:

		    if (local18 != 0)
                goto INSN_184F1883D
            endif
		    return local22
		endif
        

		INSN_184F1883D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamMatchmakingServers(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F18638
            endif

		    INSN_184F18638:

		    if (local18 != 0)
                goto INSN_184F1866D
            endif
		    return local22
		endif
        

		INSN_184F1866D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamUserStats(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F198C8
            endif

		    INSN_184F198C8:

		    if (local18 != 0)
                goto INSN_184F198FD
            endif
		    return local22
		endif
        

		INSN_184F198FD:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamApps(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F17AE8
            endif

		    INSN_184F17AE8:

		    if (local18 != 0)
                goto INSN_184F17B1D
            endif
		    return local22
		endif
        

		INSN_184F17B1D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamNetworking(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamNetworking = Steamworks.NativeMethods.ISteamClient_GetISteamNetworking()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_184F18D01
        endif
		return iSteamClient_GetISteamNetworking

		INSN_184F18D01:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamRemoteStorage(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F19408
            endif

		    INSN_184F19408:

		    if (local18 != 0)
                goto INSN_184F1943D
            endif
		    return local22
		endif
        

		INSN_184F1943D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamScreenshots(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F195D8
            endif

		    INSN_184F195D8:

		    if (local18 != 0)
                goto INSN_184F1960D
            endif
		    return local22
		endif
        

		INSN_184F1960D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamGameSearch(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F17E88
            endif

		    INSN_184F17E88:

		    if (local18 != 0)
                goto INSN_184F17EBD
            endif
		    return local22
		endif
        

		INSN_184F17EBD:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamHTTP(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamHTTP = Steamworks.NativeMethods.ISteamClient_GetISteamHTTP()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_184F181B1
        endif
		return iSteamClient_GetISteamHTTP

		INSN_184F181B1:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamUGC(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamUGC = Steamworks.NativeMethods.ISteamClient_GetISteamUGC()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_184F19731
        endif
		return iSteamClient_GetISteamUGC

		INSN_184F19731:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamAppList(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F17918
            endif

		    INSN_184F17918:

		    if (local18 != 0)
                goto INSN_184F1794D
            endif
		    return local22
		endif
        

		INSN_184F1794D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamMusic(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F18BA8
            endif

		    INSN_184F18BA8:

		    if (local18 != 0)
                goto INSN_184F18BDD
            endif
		    return local22
		endif
        

		INSN_184F18BDD:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamMusicRemote(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F189D8
            endif

		    INSN_184F189D8:

		    if (local18 != 0)
                goto INSN_184F18A0D
            endif
		    return local22
		endif
        

		INSN_184F18A0D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamHTMLSurface(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F18058
            endif

		    INSN_184F18058:

		    if (local18 != 0)
                goto INSN_184F1808D
            endif
		    return local22
		endif
        

		INSN_184F1808D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamInventory(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamInventory = Steamworks.NativeMethods.ISteamClient_GetISteamInventory()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_184F184A1
        endif
		return iSteamClient_GetISteamInventory

		INSN_184F184A1:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamVideo(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F19D68
            endif

		    INSN_184F19D68:

		    if (local18 != 0)
                goto INSN_184F19D9D
            endif
		    return local22
		endif
        

		INSN_184F19D9D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamParentalSettings(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F18E98
            endif

		    INSN_184F18E98:

		    if (local18 != 0)
                goto INSN_184F18ECD
            endif
		    return local22
		endif
        

		INSN_184F18ECD:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamInput(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F18348
            endif

		    INSN_184F18348:

		    if (local18 != 0)
                goto INSN_184F1837D
            endif
		    return local22
		endif
        

		INSN_184F1837D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamParties(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F19068
            endif

		    INSN_184F19068:

		    if (local18 != 0)
                goto INSN_184F1909D
            endif
		    return local22
		endif
        

		INSN_184F1909D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamClient
	static System.IntPtr GetISteamRemotePlay(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_184F19238
            endif

		    INSN_184F19238:

		    if (local18 != 0)
                goto INSN_184F1926D
            endif
		    return local22
		endif
        

		INSN_184F1926D:


