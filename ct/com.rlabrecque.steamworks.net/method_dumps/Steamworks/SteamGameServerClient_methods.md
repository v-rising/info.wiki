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
                goto INSN_184F1A9B8
            endif

		    INSN_184F1A9B8:

		    if (local18 != 0)
                goto INSN_184F1A9ED
            endif
		    return local22
		endif
        

		INSN_184F1A9ED:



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
            goto INSN_184F1AF74
        endif
		return iSteamClient_GetISteamUtils

		INSN_184F1AF74:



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
                goto INSN_184F1A7E8
            endif

		    INSN_184F1A7E8:

		    if (local18 != 0)
                goto INSN_184F1A81D
            endif
		    return local22
		endif
        

		INSN_184F1A81D:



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
            goto INSN_184F1AD51
        endif
		return iSteamClient_GetISteamNetworking

		INSN_184F1AD51:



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
            goto INSN_184F1AB11
        endif
		return iSteamClient_GetISteamHTTP

		INSN_184F1AB11:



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
            goto INSN_184F1AE71
        endif
		return iSteamClient_GetISteamUGC

		INSN_184F1AE71:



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
            goto INSN_184F1AC31
        endif
		return iSteamClient_GetISteamInventory

		INSN_184F1AC31:


