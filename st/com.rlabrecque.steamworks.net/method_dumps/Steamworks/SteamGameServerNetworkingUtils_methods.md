Type: SteamGameServerNetworkingUtils


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingUtils
	static System.Void InitRelayNetworkAccess()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingUtils = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingUtils

		Steamworks.NativeMethods.ISteamNetworkingUtils_InitRelayNetworkAccess(m_pSteamNetworkingUtils) //(IntPtr instancePtr)
		return


