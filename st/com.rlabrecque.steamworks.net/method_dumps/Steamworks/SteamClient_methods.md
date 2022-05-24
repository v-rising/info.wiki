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
                goto INSN_18375E528
            endif

		    INSN_18375E528:

		    if (local18 != 0)
                goto INSN_18375E55D
            endif
		    return local22
		endif
        

		INSN_18375E55D:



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
                goto INSN_18375C748
            endif

		    INSN_18375C748:

		    if (local18 != 0)
                goto INSN_18375C77D
            endif
		    return local22
		endif
        

		INSN_18375C77D:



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
            goto INSN_18375E664
        endif
		return iSteamClient_GetISteamUtils

		INSN_18375E664:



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
                goto INSN_18375D298
            endif

		    INSN_18375D298:

		    if (local18 != 0)
                goto INSN_18375D2CD
            endif
		    return local22
		endif
        

		INSN_18375D2CD:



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
                goto INSN_18375D0C8
            endif

		    INSN_18375D0C8:

		    if (local18 != 0)
                goto INSN_18375D0FD
            endif
		    return local22
		endif
        

		INSN_18375D0FD:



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
                goto INSN_18375E358
            endif

		    INSN_18375E358:

		    if (local18 != 0)
                goto INSN_18375E38D
            endif
		    return local22
		endif
        

		INSN_18375E38D:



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
                goto INSN_18375C578
            endif

		    INSN_18375C578:

		    if (local18 != 0)
                goto INSN_18375C5AD
            endif
		    return local22
		endif
        

		INSN_18375C5AD:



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
            goto INSN_18375D791
        endif
		return iSteamClient_GetISteamNetworking

		INSN_18375D791:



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
                goto INSN_18375DE98
            endif

		    INSN_18375DE98:

		    if (local18 != 0)
                goto INSN_18375DECD
            endif
		    return local22
		endif
        

		INSN_18375DECD:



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
                goto INSN_18375E068
            endif

		    INSN_18375E068:

		    if (local18 != 0)
                goto INSN_18375E09D
            endif
		    return local22
		endif
        

		INSN_18375E09D:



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
                goto INSN_18375C918
            endif

		    INSN_18375C918:

		    if (local18 != 0)
                goto INSN_18375C94D
            endif
		    return local22
		endif
        

		INSN_18375C94D:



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
            goto INSN_18375CC41
        endif
		return iSteamClient_GetISteamHTTP

		INSN_18375CC41:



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
            goto INSN_18375E1C1
        endif
		return iSteamClient_GetISteamUGC

		INSN_18375E1C1:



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
                goto INSN_18375C3A8
            endif

		    INSN_18375C3A8:

		    if (local18 != 0)
                goto INSN_18375C3DD
            endif
		    return local22
		endif
        

		INSN_18375C3DD:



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
                goto INSN_18375D638
            endif

		    INSN_18375D638:

		    if (local18 != 0)
                goto INSN_18375D66D
            endif
		    return local22
		endif
        

		INSN_18375D66D:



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
                goto INSN_18375D468
            endif

		    INSN_18375D468:

		    if (local18 != 0)
                goto INSN_18375D49D
            endif
		    return local22
		endif
        

		INSN_18375D49D:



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
                goto INSN_18375CAE8
            endif

		    INSN_18375CAE8:

		    if (local18 != 0)
                goto INSN_18375CB1D
            endif
		    return local22
		endif
        

		INSN_18375CB1D:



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
            goto INSN_18375CF31
        endif
		return iSteamClient_GetISteamInventory

		INSN_18375CF31:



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
                goto INSN_18375E7F8
            endif

		    INSN_18375E7F8:

		    if (local18 != 0)
                goto INSN_18375E82D
            endif
		    return local22
		endif
        

		INSN_18375E82D:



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
                goto INSN_18375D928
            endif

		    INSN_18375D928:

		    if (local18 != 0)
                goto INSN_18375D95D
            endif
		    return local22
		endif
        

		INSN_18375D95D:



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
                goto INSN_18375CDD8
            endif

		    INSN_18375CDD8:

		    if (local18 != 0)
                goto INSN_18375CE0D
            endif
		    return local22
		endif
        

		INSN_18375CE0D:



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
                goto INSN_18375DAF8
            endif

		    INSN_18375DAF8:

		    if (local18 != 0)
                goto INSN_18375DB2D
            endif
		    return local22
		endif
        

		INSN_18375DB2D:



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
                goto INSN_18375DCC8
            endif

		    INSN_18375DCC8:

		    if (local18 != 0)
                goto INSN_18375DCFD
            endif
		    return local22
		endif
        

		INSN_18375DCFD:


