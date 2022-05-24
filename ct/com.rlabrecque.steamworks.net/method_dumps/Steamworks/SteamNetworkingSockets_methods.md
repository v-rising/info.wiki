Type: SteamNetworkingSockets


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamNetworkingSockets
	static Steamworks.HSteamNetConnection ConnectByIPAddress(Steamworks.SteamNetworkingIPAddr& address, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamAPIContext.m_pSteamNetworkingSockets
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		address.m_ipv6 = local15
		return local14



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamNetworkingSockets
	static Steamworks.HSteamNetConnection ConnectP2P(Steamworks.SteamNetworkingIdentity& identityRemote, System.Int32 nRemoteVirtualPort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		ulong local4 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamAPIContext.m_pSteamNetworkingSockets
		ulong local15 = 0
		ulong local16 = 0
		identityRemote.m_eType = local16
		return local15



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamNetworkingSockets
	static System.Boolean CloseConnection(Steamworks.HSteamNetConnection hPeer, System.Int32 nReason, System.String pszDebug, System.Boolean bEnableLinger)
		. = 18446744073709551614
		System.UInt32 local4 = hPeer.m_HSteamNetConnection
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pszDebug) //(String str)
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamAPIContext.m_pSteamNetworkingSockets

		System.Boolean iSteamNetworkingSockets_CloseConnection = Steamworks.NativeMethods.ISteamNetworkingSockets_CloseConnection()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_184F1E64A
        endif
		return iSteamNetworkingSockets_CloseConnection

		INSN_184F1E64A:


