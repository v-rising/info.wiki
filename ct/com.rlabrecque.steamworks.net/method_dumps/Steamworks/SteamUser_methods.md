Type: SteamUser


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUser
	static Steamworks.CSteamID GetSteamID()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUser = Steamworks.CSteamAPIContext.m_pSteamUser
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUser
	static Steamworks.HAuthTicket GetAuthSessionTicket(System.Byte[] pTicket, System.Int32 cbMaxTicket, System.UInt32& pcbTicket)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUser = Steamworks.CSteamAPIContext.m_pSteamUser
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUser
	static System.Void CancelAuthTicket(Steamworks.HAuthTicket hAuthTicket)
		System.UInt32 local1 = hAuthTicket.m_HAuthTicket
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUser = Steamworks.CSteamAPIContext.m_pSteamUser
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUser
	static Steamworks.SteamAPICall_t RequestEncryptedAppTicket(System.Byte[] pDataToInclude, System.Int32 cbDataToInclude)
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUser = Steamworks.CSteamAPIContext.m_pSteamUser
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUser
	static System.Boolean GetEncryptedAppTicket(System.Byte[] pTicket, System.Int32 cbMaxTicket, System.UInt32& pcbTicket)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUser = Steamworks.CSteamAPIContext.m_pSteamUser
		System.Boolean local14 = constant10 != 0
		return local14


