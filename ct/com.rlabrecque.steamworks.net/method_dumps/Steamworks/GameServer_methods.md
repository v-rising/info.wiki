Type: GameServer


	Generated Pseudocode:

	Declaring Type: Steamworks.GameServer
	static System.Boolean Init(System.UInt32 unIP, System.UInt16 usGamePort, System.UInt16 usQueryPort, Steamworks.EServerMode eServerMode, System.String pchVersionString)
		System.Int32 local6 = eServerMode.value__
		ulong local8 = 0
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor()

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()
		    System.IntPtr handle = uTF8StringHandle.handle

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            
		    System.Boolean local23 = handle != 0

		    if (uTF8StringHandle == 0)
                goto INSN_184F0DC3A
            endif

		    INSN_184F0DC3A:

		    if (constant16 != 0)
                goto INSN_184F0DCA8
            endif

		    if (local23 == False)
                goto INSN_184F0DC76
            endif
		    ulong local25 = 0

		    System.Boolean boolean = Steamworks.CSteamGameServerAPIContext.Init()
		    local23 = boolean

		    if (boolean == False)
                goto INSN_184F0DC76
            endif
		    ulong local27 = 0

		    Steamworks.CallbackDispatcher.Initialize()

		    INSN_184F0DC76:
		    boolean = local23
		    return boolean
		endif
        

		INSN_184F0DCA8:



	Generated Pseudocode:

	Declaring Type: Steamworks.GameServer
	static System.Void Shutdown()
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
		ulong local7 = 0

		Steamworks.CallbackDispatcher.Shutdown()
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.GameServer
	static System.Void RunCallbacks()

		Steamworks.CallbackDispatcher.RunFrame(True) //(Boolean isGameServer)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.GameServer
	static Steamworks.HSteamPipe GetHSteamPipe()
		ulong local0 = 0

		System.Int32 int32 = Steamworks.NativeMethods.SteamGameServer_GetHSteamPipe()
		return int32



	Generated Pseudocode:

	Declaring Type: Steamworks.GameServer
	static Steamworks.HSteamUser GetHSteamUser()
		return constant5


