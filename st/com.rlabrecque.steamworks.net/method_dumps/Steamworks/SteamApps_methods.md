Type: SteamApps


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamApps
	static System.String GetCurrentGameLanguage()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamApps = Steamworks.CSteamAPIContext.m_pSteamApps

		System.String string = Steamworks.InteropHelp.PtrToStringUTF8({'constant10' (constant value of type System.IntPtr)}) //(IntPtr nativeUtf8)
		return string



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamApps
	static System.Boolean GetCurrentBetaName(System.String& pchName, System.Int32 cchNameBufferSize)
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(cchNameBufferSize) //(Int32 cb)
		System.IntPtr m_pSteamApps = Steamworks.CSteamAPIContext.m_pSteamApps
		System.Boolean local14 = constant18 != 0
		m_pSteamApps = intPtr

		System.String string = Steamworks.InteropHelp.PtrToStringUTF8(m_pSteamApps) //(IntPtr nativeUtf8)
		ulong local17 = 0
		pchName. = local17

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		return local14



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamApps
	static System.Boolean BIsAppInstalled(Steamworks.AppId_t appID)
		System.UInt32 local1 = appID.m_AppId
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamApps = Steamworks.CSteamAPIContext.m_pSteamApps
		System.Boolean local12 = constant10 != 0
		return local12



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamApps
	static Steamworks.CSteamID GetAppOwner()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamApps = Steamworks.CSteamAPIContext.m_pSteamApps
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamApps
	static System.Int32 GetLaunchCommandLine(System.String& pszCommandLine, System.Int32 cubCommandLine)
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(cubCommandLine) //(Int32 cb)
		System.IntPtr m_pSteamApps = Steamworks.CSteamAPIContext.m_pSteamApps
		m_pSteamApps = intPtr

		System.String string = Steamworks.InteropHelp.PtrToStringUTF8(m_pSteamApps) //(IntPtr nativeUtf8)
		ulong local16 = 0
		pszCommandLine. = local16

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		return constant18


