Type: SteamNetworkingUtils


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamNetworkingUtils
	static System.Void InitRelayNetworkAccess()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamNetworkingUtils = Steamworks.CSteamAPIContext.m_pSteamNetworkingUtils

		Steamworks.NativeMethods.ISteamNetworkingUtils_InitRelayNetworkAccess(m_pSteamNetworkingUtils) //(IntPtr instancePtr)
		return


