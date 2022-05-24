Type: CSteamGameServerAPIContext


	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamGameServerAPIContext
	static System.Void Clear()
		ulong local0 = 0
		Steamworks.CSteamGameServerAPIContext.m_pSteamClient = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamUtils = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamNetworking = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamGameServerStats = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamHTTP = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamInventory = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamUGC = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingUtils = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets = local0
		Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingMessages = local0
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamGameServerAPIContext
	static System.Boolean Init()
		ulong local1 = 0
		System.Int32 1 = 1
		ulong local9 = 0

		System.Int32 int32 = Steamworks.NativeMethods.SteamGameServer_GetHSteamPipe()

		if (int32 != 0)
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle..ctor("SteamClient020") //(String str)

		    System.IntPtr intPtr = Steamworks.NativeMethods.SteamInternal_CreateInterface(uTF8StringHandle) //(UTF8StringHandle ver)
		    Steamworks.CSteamGameServerAPIContext.m_pSteamClient = intPtr

		    if (uTF8StringHandle != 0)
		    endif
            

		    if (constant29 != 0)
                goto INSN_18374FB28
            endif

		    if (local16 == 0)
                goto INSN_18374F671
            endif
		    System.Int32 local18 = local16 - 1

		    INSN_18374F671:
		    ulong local20 = 0
		    System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient

		    System.Boolean boolean = m_pSteamClient.Equals(local20) //(Object obj)

		    if (boolean != False)
                goto INSN_18374FB17
            endif

		    System.IntPtr iSteamGameServer = Steamworks.SteamGameServerClient.GetISteamGameServer()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer = iSteamGameServer
		    ulong local26 = 0
		    System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer

		    System.Boolean boolean2 = m_pSteamGameServer.Equals(local26) //(Object obj)

		    if (boolean2 != False)
                goto INSN_18374FB17
            endif

		    System.IntPtr iSteamUtils = Steamworks.SteamGameServerClient.GetISteamUtils()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamUtils = iSteamUtils
		    ulong local32 = 0
		    System.IntPtr m_pSteamUtils = Steamworks.CSteamGameServerAPIContext.m_pSteamUtils

		    System.Boolean boolean3 = m_pSteamUtils.Equals(local32) //(Object obj)

		    if (boolean3 != False)
                goto INSN_18374FB17
            endif

		    System.IntPtr iSteamNetworking = Steamworks.SteamGameServerClient.GetISteamNetworking()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamNetworking = iSteamNetworking
		    ulong local38 = 0
		    System.IntPtr m_pSteamNetworking = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworking

		    System.Boolean boolean4 = m_pSteamNetworking.Equals(local38) //(Object obj)

		    if (boolean4 != False)
                goto INSN_18374FB17
            endif

		    System.IntPtr iSteamGameServerStats = Steamworks.SteamGameServerClient.GetISteamGameServerStats()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamGameServerStats = iSteamGameServerStats
		    ulong local44 = 0
		    System.IntPtr m_pSteamGameServerStats = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServerStats

		    System.Boolean boolean5 = m_pSteamGameServerStats.Equals(local44) //(Object obj)

		    if (boolean5 != False)
                goto INSN_18374FB17
            endif

		    System.IntPtr iSteamHTTP = Steamworks.SteamGameServerClient.GetISteamHTTP()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamHTTP = iSteamHTTP
		    ulong local50 = 0
		    System.IntPtr m_pSteamHTTP = Steamworks.CSteamGameServerAPIContext.m_pSteamHTTP

		    System.Boolean boolean6 = m_pSteamHTTP.Equals(local50) //(Object obj)

		    if (boolean6 != False)
                goto INSN_18374FB17
            endif

		    System.IntPtr iSteamInventory = Steamworks.SteamGameServerClient.GetISteamInventory()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamInventory = iSteamInventory
		    ulong local56 = 0
		    System.IntPtr m_pSteamInventory = Steamworks.CSteamGameServerAPIContext.m_pSteamInventory

		    System.Boolean boolean7 = m_pSteamInventory.Equals(local56) //(Object obj)

		    if (boolean7 != False)
                goto INSN_18374FB17
            endif

		    System.IntPtr iSteamUGC = Steamworks.SteamGameServerClient.GetISteamUGC()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamUGC = iSteamUGC
		    ulong local62 = 0
		    System.IntPtr m_pSteamUGC = Steamworks.CSteamGameServerAPIContext.m_pSteamUGC

		    System.Boolean boolean8 = m_pSteamUGC.Equals(local62) //(Object obj)

		    if (boolean8 != False)
                goto INSN_18374FB17
            endif
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle2 = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle2..ctor("SteamNetworkingUtils004") //(String str)

		    System.IntPtr intPtr2 = Steamworks.NativeMethods.SteamInternal_FindOrCreateUserInterface()
		    ulong local70 = 0

		    System.Boolean boolean9 = System.IntPtr.op_Inequality(intPtr2, local70) //(IntPtr value1, IntPtr value2)

		    if (boolean9 == False)
                goto INSN_18374F8EB
            endif

		    System.IntPtr intPtr3 = Steamworks.NativeMethods.SteamInternal_FindOrCreateUserInterface()

		    INSN_18374F8EB:

		    System.IntPtr intPtr4 = Steamworks.NativeMethods.SteamInternal_FindOrCreateGameServerInterface()
		    intPtr3 = intPtr4
		    Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingUtils = intPtr3
		    local18 += 1

		    if (uTF8StringHandle2 == 0)
                goto INSN_18374F94D
            endif

		    INSN_18374F94D:

		    if (constant85 != 0)
                goto INSN_18374FB33
            endif

		    if (local18 == 0)
                goto INSN_18374F96F
            endif
		    System.Int32 local77 = local18 - 1
		    local18 = local77
		    if ( == 395) local18 = local77

		    INSN_18374F96F:
		    ulong local79 = 0
		    System.IntPtr m_pSteamNetworkingUtils = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingUtils

		    System.Boolean boolean10 = m_pSteamNetworkingUtils.Equals(local79) //(Object obj)

		    if (boolean10 != False)
                goto INSN_18374FB17
            endif
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle3 = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle3..ctor("SteamNetworkingSockets012") //(String str)

		    System.IntPtr intPtr5 = Steamworks.NativeMethods.SteamInternal_FindOrCreateGameServerInterface()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets = intPtr5
		    local18 += 1

		    if (uTF8StringHandle3 == 0)
                goto INSN_18374FA24
            endif

		    INSN_18374FA24:

		    if (constant98 != 0)
                goto INSN_18374FB3E
            endif

		    if (local18 == 0)
                goto INSN_18374FA42
            endif
		    System.Int32 local88 = local18 - 1
		    local18 = local88
		    if ( == 453) local18 = local88

		    INSN_18374FA42:
		    ulong local90 = 0
		    System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets

		    System.Boolean boolean11 = m_pSteamNetworkingSockets.Equals(local90) //(Object obj)

		    if (boolean11 != False)
                goto INSN_18374FB17
            endif
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle4 = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle4..ctor("SteamNetworkingMessages002") //(String str)

		    System.IntPtr intPtr6 = Steamworks.NativeMethods.SteamInternal_FindOrCreateGameServerInterface()
		    Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingMessages = intPtr6

		    if (uTF8StringHandle4 == 0)
                goto INSN_18374FAE2
            endif

		    INSN_18374FAE2:
		    ulong local99 = 0

		    if (constant111 != 0)
                goto INSN_18374FB49
            endif
		    System.IntPtr m_pSteamNetworkingMessages = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingMessages

		    System.Boolean boolean12 = m_pSteamNetworkingMessages.Equals(local99) //(Object obj)
		    System.Boolean local103 = boolean12 == False
		    return local103
		endif
        
		ulong local104 = 0
		return local104

		INSN_18374FB28:

		INSN_18374FB33:

		INSN_18374FB3E:

		INSN_18374FB49:



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamGameServerAPIContext
	static System.IntPtr GetSteamClient()
		System.IntPtr m_pSteamClient = Steamworks.CSteamGameServerAPIContext.m_pSteamClient
		return m_pSteamClient



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamGameServerAPIContext
	static System.IntPtr GetSteamGameServer()
		System.IntPtr m_pSteamGameServer = Steamworks.CSteamGameServerAPIContext.m_pSteamGameServer
		return m_pSteamGameServer



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamGameServerAPIContext
	static System.IntPtr GetSteamUtils()
		System.IntPtr m_pSteamUtils = Steamworks.CSteamGameServerAPIContext.m_pSteamUtils
		return m_pSteamUtils



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamGameServerAPIContext
	static System.IntPtr GetSteamNetworkingUtils()
		System.IntPtr m_pSteamNetworkingUtils = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingUtils
		return m_pSteamNetworkingUtils



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamGameServerAPIContext
	static System.IntPtr GetSteamNetworkingSockets()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		return m_pSteamNetworkingSockets


