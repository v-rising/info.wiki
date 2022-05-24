Type: SteamGameServerUtils


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerUtils
	static Steamworks.AppId_t GetAppID()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamUtils = Steamworks.CSteamGameServerAPIContext.m_pSteamUtils

		System.UInt32 iSteamUtils_GetAppID = Steamworks.NativeMethods.ISteamUtils_GetAppID(m_pSteamUtils) //(IntPtr instancePtr)
		return iSteamUtils_GetAppID


