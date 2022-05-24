Type: SteamAPI


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamAPI
	static System.Boolean Init()
		System.Boolean local7 = constant8 != 0
		ulong local8 = 0

		System.Boolean boolean = Steamworks.CSteamAPIContext.Init()
		local7 = boolean

		if (local7 != False)
		    ulong local10 = 0

		    Steamworks.CallbackDispatcher.Initialize()
		endif
        
		boolean = local7
		return boolean



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamAPI
	static System.Void Shutdown()
		ulong local0 = 0
		Steamworks.CSteamAPIContext.m_pSteamClient = local0
		Steamworks.CSteamAPIContext.m_pSteamUser = local0
		Steamworks.CSteamAPIContext.m_pSteamFriends = local0
		Steamworks.CSteamAPIContext.m_pSteamUtils = local0
		Steamworks.CSteamAPIContext.m_pSteamMatchmaking = local0
		Steamworks.CSteamAPIContext.m_pSteamUserStats = local0
		Steamworks.CSteamAPIContext.m_pSteamApps = local0
		Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers = local0
		Steamworks.CSteamAPIContext.m_pSteamNetworking = local0
		Steamworks.CSteamAPIContext.m_pSteamRemoteStorage = local0
		Steamworks.CSteamAPIContext.m_pSteamHTTP = local0
		Steamworks.CSteamAPIContext.m_pSteamScreenshots = local0
		Steamworks.CSteamAPIContext.m_pSteamGameSearch = local0
		Steamworks.CSteamAPIContext.m_pSteamMusic = local0
		Steamworks.CSteamAPIContext.m_pController = local0
		Steamworks.CSteamAPIContext.m_pSteamUGC = local0
		Steamworks.CSteamAPIContext.m_pSteamAppList = local0
		Steamworks.CSteamAPIContext.m_pSteamMusic = local0
		Steamworks.CSteamAPIContext.m_pSteamMusicRemote = local0
		Steamworks.CSteamAPIContext.m_pSteamHTMLSurface = local0
		Steamworks.CSteamAPIContext.m_pSteamInventory = local0
		Steamworks.CSteamAPIContext.m_pSteamVideo = local0
		Steamworks.CSteamAPIContext.m_pSteamParentalSettings = local0
		Steamworks.CSteamAPIContext.m_pSteamInput = local0
		Steamworks.CSteamAPIContext.m_pSteamParties = local0
		Steamworks.CSteamAPIContext.m_pSteamRemotePlay = local0
		Steamworks.CSteamAPIContext.m_pSteamNetworkingUtils = local0
		Steamworks.CSteamAPIContext.m_pSteamNetworkingSockets = local0
		Steamworks.CSteamAPIContext.m_pSteamNetworkingMessages = local0
		ulong local7 = 0

		Steamworks.CallbackDispatcher.Shutdown()
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamAPI
	static System.Void RunCallbacks()
		ulong local1 = 0

		Steamworks.CallbackDispatcher.RunFrame(local1) //(Boolean isGameServer)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamAPI
	static System.Boolean IsSteamRunning()
		System.Boolean local7 = constant5 != 0
		return local7



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamAPI
	static Steamworks.HSteamPipe GetHSteamPipe()
		ulong local0 = 0

		System.Int32 int32 = Steamworks.NativeMethods.SteamAPI_GetHSteamPipe()
		return int32



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamAPI
	static Steamworks.HSteamUser GetHSteamUser()
		return constant5


