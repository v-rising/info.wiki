Type: CSteamAPIContext


	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.Void Clear()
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
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.Boolean Init()
		ulong local1 = 0
		System.Int32 1 = 1
		ulong local9 = 0

		System.Int32 int32 = Steamworks.NativeMethods.SteamAPI_GetHSteamPipe()

		if (int32 != 0)
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle..ctor("SteamClient020") //(String str)

		    System.IntPtr intPtr = Steamworks.NativeMethods.SteamInternal_CreateInterface(uTF8StringHandle) //(UTF8StringHandle ver)
		    Steamworks.CSteamAPIContext.m_pSteamClient = intPtr

		    if (uTF8StringHandle != 0)
		    endif
            

		    if (constant45 != 0)
                goto INSN_184F0A760
            endif

		    if (local16 == 0)
                goto INSN_184F09DD1
            endif
		    System.Int32 local18 = local16 - 1

		    INSN_184F09DD1:
		    ulong local20 = 0
		    System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient

		    System.Boolean boolean = m_pSteamClient.Equals(local20) //(Object obj)

		    if (boolean != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamUser = Steamworks.SteamClient.GetISteamUser()
		    Steamworks.CSteamAPIContext.m_pSteamUser = iSteamUser
		    ulong local26 = 0
		    System.IntPtr m_pSteamUser = Steamworks.CSteamAPIContext.m_pSteamUser

		    System.Boolean boolean2 = m_pSteamUser.Equals(local26) //(Object obj)

		    if (boolean2 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamFriends = Steamworks.SteamClient.GetISteamFriends()
		    Steamworks.CSteamAPIContext.m_pSteamFriends = iSteamFriends
		    ulong local32 = 0
		    System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends

		    System.Boolean boolean3 = m_pSteamFriends.Equals(local32) //(Object obj)

		    if (boolean3 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamUtils = Steamworks.SteamClient.GetISteamUtils()
		    Steamworks.CSteamAPIContext.m_pSteamUtils = iSteamUtils
		    ulong local38 = 0
		    System.IntPtr m_pSteamUtils = Steamworks.CSteamAPIContext.m_pSteamUtils

		    System.Boolean boolean4 = m_pSteamUtils.Equals(local38) //(Object obj)

		    if (boolean4 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamMatchmaking = Steamworks.SteamClient.GetISteamMatchmaking()
		    Steamworks.CSteamAPIContext.m_pSteamMatchmaking = iSteamMatchmaking
		    ulong local44 = 0
		    System.IntPtr m_pSteamMatchmaking = Steamworks.CSteamAPIContext.m_pSteamMatchmaking

		    System.Boolean boolean5 = m_pSteamMatchmaking.Equals(local44) //(Object obj)

		    if (boolean5 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamMatchmakingServers = Steamworks.SteamClient.GetISteamMatchmakingServers()
		    Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers = iSteamMatchmakingServers
		    ulong local50 = 0
		    System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers

		    System.Boolean boolean6 = m_pSteamMatchmakingServers.Equals(local50) //(Object obj)

		    if (boolean6 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamUserStats = Steamworks.SteamClient.GetISteamUserStats()
		    Steamworks.CSteamAPIContext.m_pSteamUserStats = iSteamUserStats
		    ulong local56 = 0
		    System.IntPtr m_pSteamUserStats = Steamworks.CSteamAPIContext.m_pSteamUserStats

		    System.Boolean boolean7 = m_pSteamUserStats.Equals(local56) //(Object obj)

		    if (boolean7 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamApps = Steamworks.SteamClient.GetISteamApps()
		    Steamworks.CSteamAPIContext.m_pSteamApps = iSteamApps
		    ulong local62 = 0
		    System.IntPtr m_pSteamApps = Steamworks.CSteamAPIContext.m_pSteamApps

		    System.Boolean boolean8 = m_pSteamApps.Equals(local62) //(Object obj)

		    if (boolean8 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamNetworking = Steamworks.SteamClient.GetISteamNetworking()
		    Steamworks.CSteamAPIContext.m_pSteamNetworking = iSteamNetworking
		    ulong local68 = 0
		    System.IntPtr m_pSteamNetworking = Steamworks.CSteamAPIContext.m_pSteamNetworking

		    System.Boolean boolean9 = m_pSteamNetworking.Equals(local68) //(Object obj)

		    if (boolean9 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamRemoteStorage = Steamworks.SteamClient.GetISteamRemoteStorage()
		    Steamworks.CSteamAPIContext.m_pSteamRemoteStorage = iSteamRemoteStorage
		    ulong local74 = 0
		    System.IntPtr m_pSteamRemoteStorage = Steamworks.CSteamAPIContext.m_pSteamRemoteStorage

		    System.Boolean boolean10 = m_pSteamRemoteStorage.Equals(local74) //(Object obj)

		    if (boolean10 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamScreenshots = Steamworks.SteamClient.GetISteamScreenshots()
		    Steamworks.CSteamAPIContext.m_pSteamScreenshots = iSteamScreenshots
		    ulong local80 = 0
		    System.IntPtr m_pSteamScreenshots = Steamworks.CSteamAPIContext.m_pSteamScreenshots

		    System.Boolean boolean11 = m_pSteamScreenshots.Equals(local80) //(Object obj)

		    if (boolean11 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamGameSearch = Steamworks.SteamClient.GetISteamGameSearch()
		    Steamworks.CSteamAPIContext.m_pSteamGameSearch = iSteamGameSearch
		    ulong local86 = 0
		    System.IntPtr m_pSteamGameSearch = Steamworks.CSteamAPIContext.m_pSteamGameSearch

		    System.Boolean boolean12 = m_pSteamGameSearch.Equals(local86) //(Object obj)

		    if (boolean12 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamHTTP = Steamworks.SteamClient.GetISteamHTTP()
		    Steamworks.CSteamAPIContext.m_pSteamHTTP = iSteamHTTP
		    ulong local92 = 0
		    System.IntPtr m_pSteamHTTP = Steamworks.CSteamAPIContext.m_pSteamHTTP

		    System.Boolean boolean13 = m_pSteamHTTP.Equals(local92) //(Object obj)

		    if (boolean13 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamUGC = Steamworks.SteamClient.GetISteamUGC()
		    Steamworks.CSteamAPIContext.m_pSteamUGC = iSteamUGC
		    ulong local98 = 0
		    System.IntPtr m_pSteamUGC = Steamworks.CSteamAPIContext.m_pSteamUGC

		    System.Boolean boolean14 = m_pSteamUGC.Equals(local98) //(Object obj)

		    if (boolean14 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamAppList = Steamworks.SteamClient.GetISteamAppList()
		    Steamworks.CSteamAPIContext.m_pSteamAppList = iSteamAppList
		    ulong local104 = 0
		    System.IntPtr m_pSteamAppList = Steamworks.CSteamAPIContext.m_pSteamAppList

		    System.Boolean boolean15 = m_pSteamAppList.Equals(local104) //(Object obj)

		    if (boolean15 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamMusic = Steamworks.SteamClient.GetISteamMusic()
		    Steamworks.CSteamAPIContext.m_pSteamMusic = iSteamMusic
		    ulong local110 = 0
		    System.IntPtr m_pSteamMusic = Steamworks.CSteamAPIContext.m_pSteamMusic

		    System.Boolean boolean16 = m_pSteamMusic.Equals(local110) //(Object obj)

		    if (boolean16 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamMusicRemote = Steamworks.SteamClient.GetISteamMusicRemote()
		    Steamworks.CSteamAPIContext.m_pSteamMusicRemote = iSteamMusicRemote
		    ulong local116 = 0
		    System.IntPtr m_pSteamMusicRemote = Steamworks.CSteamAPIContext.m_pSteamMusicRemote

		    System.Boolean boolean17 = m_pSteamMusicRemote.Equals(local116) //(Object obj)

		    if (boolean17 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamHTMLSurface = Steamworks.SteamClient.GetISteamHTMLSurface()
		    Steamworks.CSteamAPIContext.m_pSteamHTMLSurface = iSteamHTMLSurface
		    ulong local122 = 0
		    System.IntPtr m_pSteamHTMLSurface = Steamworks.CSteamAPIContext.m_pSteamHTMLSurface

		    System.Boolean boolean18 = m_pSteamHTMLSurface.Equals(local122) //(Object obj)

		    if (boolean18 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamInventory = Steamworks.SteamClient.GetISteamInventory()
		    Steamworks.CSteamAPIContext.m_pSteamInventory = iSteamInventory
		    ulong local128 = 0
		    System.IntPtr m_pSteamInventory = Steamworks.CSteamAPIContext.m_pSteamInventory

		    System.Boolean boolean19 = m_pSteamInventory.Equals(local128) //(Object obj)

		    if (boolean19 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamVideo = Steamworks.SteamClient.GetISteamVideo()
		    Steamworks.CSteamAPIContext.m_pSteamVideo = iSteamVideo
		    ulong local134 = 0
		    System.IntPtr m_pSteamVideo = Steamworks.CSteamAPIContext.m_pSteamVideo

		    System.Boolean boolean20 = m_pSteamVideo.Equals(local134) //(Object obj)

		    if (boolean20 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamParentalSettings = Steamworks.SteamClient.GetISteamParentalSettings()
		    Steamworks.CSteamAPIContext.m_pSteamParentalSettings = iSteamParentalSettings
		    ulong local140 = 0
		    System.IntPtr m_pSteamParentalSettings = Steamworks.CSteamAPIContext.m_pSteamParentalSettings

		    System.Boolean boolean21 = m_pSteamParentalSettings.Equals(local140) //(Object obj)

		    if (boolean21 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamInput = Steamworks.SteamClient.GetISteamInput()
		    Steamworks.CSteamAPIContext.m_pSteamInput = iSteamInput
		    ulong local146 = 0
		    System.IntPtr m_pSteamInput = Steamworks.CSteamAPIContext.m_pSteamInput

		    System.Boolean boolean22 = m_pSteamInput.Equals(local146) //(Object obj)

		    if (boolean22 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamParties = Steamworks.SteamClient.GetISteamParties()
		    Steamworks.CSteamAPIContext.m_pSteamParties = iSteamParties
		    ulong local152 = 0
		    System.IntPtr m_pSteamParties = Steamworks.CSteamAPIContext.m_pSteamParties

		    System.Boolean boolean23 = m_pSteamParties.Equals(local152) //(Object obj)

		    if (boolean23 != False)
                goto INSN_184F0A74F
            endif

		    System.IntPtr iSteamRemotePlay = Steamworks.SteamClient.GetISteamRemotePlay()
		    Steamworks.CSteamAPIContext.m_pSteamRemotePlay = iSteamRemotePlay
		    ulong local158 = 0
		    System.IntPtr m_pSteamRemotePlay = Steamworks.CSteamAPIContext.m_pSteamRemotePlay

		    System.Boolean boolean24 = m_pSteamRemotePlay.Equals(local158) //(Object obj)

		    if (boolean24 != False)
                goto INSN_184F0A74F
            endif
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle2 = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle2..ctor("SteamNetworkingUtils004") //(String str)

		    System.IntPtr intPtr2 = Steamworks.NativeMethods.SteamInternal_FindOrCreateUserInterface()
		    ulong local166 = 0

		    System.Boolean boolean25 = System.IntPtr.op_Inequality(intPtr2, local166) //(IntPtr value1, IntPtr value2)

		    if (boolean25 == False)
                goto INSN_184F0A511
            endif

		    System.IntPtr intPtr3 = Steamworks.NativeMethods.SteamInternal_FindOrCreateUserInterface()

		    INSN_184F0A511:

		    System.IntPtr intPtr4 = Steamworks.NativeMethods.SteamInternal_FindOrCreateGameServerInterface()
		    intPtr3 = intPtr4
		    Steamworks.CSteamAPIContext.m_pSteamNetworkingUtils = intPtr3
		    local18 += 1

		    if (uTF8StringHandle2 == 0)
                goto INSN_184F0A576
            endif

		    INSN_184F0A576:

		    if (constant197 != 0)
                goto INSN_184F0A76B
            endif

		    if (local18 == 0)
                goto INSN_184F0A598
            endif
		    System.Int32 local173 = local18 - 1
		    local18 = local173
		    if ( == 971) local18 = local173

		    INSN_184F0A598:
		    ulong local175 = 0
		    System.IntPtr m_pSteamNetworkingUtils = Steamworks.CSteamAPIContext.m_pSteamNetworkingUtils

		    System.Boolean boolean26 = m_pSteamNetworkingUtils.Equals(local175) //(Object obj)

		    if (boolean26 != False)
                goto INSN_184F0A74F
            endif
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle3 = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle3..ctor("SteamNetworkingSockets012") //(String str)

		    System.IntPtr intPtr5 = Steamworks.NativeMethods.SteamInternal_FindOrCreateUserInterface()
		    Steamworks.CSteamAPIContext.m_pSteamNetworkingSockets = intPtr5
		    local18 += 1

		    if (uTF8StringHandle3 == 0)
                goto INSN_184F0A653
            endif

		    INSN_184F0A653:

		    if (constant210 != 0)
                goto INSN_184F0A776
            endif

		    if (local18 == 0)
                goto INSN_184F0A671
            endif
		    System.Int32 local184 = local18 - 1
		    local18 = local184
		    if ( == 0x405) local18 = local184

		    INSN_184F0A671:
		    ulong local186 = 0
		    System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamAPIContext.m_pSteamNetworkingSockets

		    System.Boolean boolean27 = m_pSteamNetworkingSockets.Equals(local186) //(Object obj)

		    if (boolean27 != False)
                goto INSN_184F0A74F
            endif
		    Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle4 = new Steamworks.InteropHelp/UTF8StringHandle()

		    uTF8StringHandle4..ctor("SteamNetworkingMessages002") //(String str)

		    System.IntPtr intPtr6 = Steamworks.NativeMethods.SteamInternal_FindOrCreateUserInterface()
		    Steamworks.CSteamAPIContext.m_pSteamNetworkingMessages = intPtr6

		    if (uTF8StringHandle4 == 0)
                goto INSN_184F0A717
            endif

		    INSN_184F0A717:
		    ulong local195 = 0

		    if (constant223 != 0)
                goto INSN_184F0A781
            endif
		    System.IntPtr m_pSteamNetworkingMessages = Steamworks.CSteamAPIContext.m_pSteamNetworkingMessages

		    System.Boolean boolean28 = m_pSteamNetworkingMessages.Equals(local195) //(Object obj)
		    System.Boolean local199 = boolean28 == False
		    return local199
		endif
        
		ulong local200 = 0
		return local200

		INSN_184F0A760:

		INSN_184F0A76B:

		INSN_184F0A776:

		INSN_184F0A781:



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamClient()
		System.IntPtr m_pSteamClient = Steamworks.CSteamAPIContext.m_pSteamClient
		return m_pSteamClient



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamUser()
		System.IntPtr m_pSteamUser = Steamworks.CSteamAPIContext.m_pSteamUser
		return m_pSteamUser



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamFriends()
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends
		return m_pSteamFriends



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamUtils()
		System.IntPtr m_pSteamUtils = Steamworks.CSteamAPIContext.m_pSteamUtils
		return m_pSteamUtils



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamApps()
		System.IntPtr m_pSteamApps = Steamworks.CSteamAPIContext.m_pSteamApps
		return m_pSteamApps



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamMatchmakingServers()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers
		return m_pSteamMatchmakingServers



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamNetworkingUtils()
		System.IntPtr m_pSteamNetworkingUtils = Steamworks.CSteamAPIContext.m_pSteamNetworkingUtils
		return m_pSteamNetworkingUtils



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamAPIContext
	static System.IntPtr GetSteamNetworkingSockets()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamAPIContext.m_pSteamNetworkingSockets
		return m_pSteamNetworkingSockets


