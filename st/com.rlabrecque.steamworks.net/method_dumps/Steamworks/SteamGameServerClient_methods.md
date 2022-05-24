Type: SteamGameServerClient


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerClient
	static System.IntPtr GetISteamGameServer(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamUser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_18375F448
            endif

		    INSN_18375F448:

		    if (local18 != 0)
                goto INSN_18375F47D
            endif
		    return local22
		endif
        

		INSN_18375F47D:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerClient
	static System.IntPtr GetISteamUtils(Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		ulong local4 = 0
		ulong local5 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamUtils = Steamworks.NativeMethods.ISteamClient_GetISteamUtils()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_18375FA04
        endif
		return iSteamClient_GetISteamUtils

		INSN_18375FA04:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerClient
	static System.IntPtr GetISteamGameServerStats(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		. = 18446744073709551614
		System.Int32 local3 = hSteamPipe.m_HSteamPipe
		System.Int32 local4 = hSteamuser.m_HSteamUser
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if (uTF8StringHandle == 0)
                goto INSN_18375F278
            endif

		    INSN_18375F278:

		    if (local18 != 0)
                goto INSN_18375F2AD
            endif
		    return local22
		endif
        

		INSN_18375F2AD:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerClient
	static System.IntPtr GetISteamNetworking(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamNetworking = Steamworks.NativeMethods.ISteamClient_GetISteamNetworking()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_18375F7E1
        endif
		return iSteamClient_GetISteamNetworking

		INSN_18375F7E1:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerClient
	static System.IntPtr GetISteamHTTP(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamHTTP = Steamworks.NativeMethods.ISteamClient_GetISteamHTTP()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_18375F5A1
        endif
		return iSteamClient_GetISteamHTTP

		INSN_18375F5A1:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerClient
	static System.IntPtr GetISteamUGC(Steamworks.HSteamUser hSteamUser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamUser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamUGC = Steamworks.NativeMethods.ISteamClient_GetISteamUGC()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_18375F901
        endif
		return iSteamClient_GetISteamUGC

		INSN_18375F901:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerClient
	static System.IntPtr GetISteamInventory(Steamworks.HSteamUser hSteamuser, Steamworks.HSteamPipe hSteamPipe, System.String pchVersion)
		System.Int32 local4 = hSteamPipe.m_HSteamPipe
		System.Int32 local5 = hSteamuser.m_HSteamUser
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchVersion) //(String str)
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		System.IntPtr iSteamClient_GetISteamInventory = Steamworks.NativeMethods.ISteamClient_GetISteamInventory()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_18375F6C1
        endif
		return iSteamClient_GetISteamInventory

		INSN_18375F6C1:


