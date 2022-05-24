Type: SteamGameServerNetworkingSockets


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static Steamworks.HSteamListenSocket CreateListenSocketIP(Steamworks.SteamNetworkingIPAddr& localAddress, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		localAddress.m_ipv6 = local15
		return local14



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static Steamworks.HSteamListenSocket CreateListenSocketP2P(System.Int32 nLocalVirtualPort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		nOptions = nLocalVirtualPort
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static Steamworks.EResult AcceptConnection(Steamworks.HSteamNetConnection hConn)
		System.UInt32 local1 = hConn.m_HSteamNetConnection
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		return constant10



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static System.Boolean CloseConnection(Steamworks.HSteamNetConnection hPeer, System.Int32 nReason, System.String pszDebug, System.Boolean bEnableLinger)
		. = 18446744073709551614
		System.UInt32 local4 = hPeer.m_HSteamNetConnection
		ulong local6 = 0
		ulong local7 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pszDebug) //(String str)
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets

		System.Boolean iSteamNetworkingSockets_CloseConnection = Steamworks.NativeMethods.ISteamNetworkingSockets_CloseConnection()

		if (uTF8StringHandle != 0)
		endif
        

		if (constant10 != 0)
            goto INSN_18375FCB7
        endif
		return iSteamNetworkingSockets_CloseConnection

		INSN_18375FCB7:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static System.Boolean CloseListenSocket(Steamworks.HSteamListenSocket hSocket)
		System.UInt32 local1 = hSocket.m_HSteamListenSocket
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		System.Boolean local12 = constant10 != 0
		return local12



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static Steamworks.HSteamListenSocket CreateHostedDedicatedServerListenSocket(System.Int32 nLocalVirtualPort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		nOptions = nLocalVirtualPort
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static System.Boolean BeginAsyncRequestFakeIP(System.Int32 nNumPorts)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		System.Boolean local11 = constant10 != 0
		return local11



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static System.Void GetFakeIP(System.Int32 idxFirstPort, Steamworks.SteamNetworkingFakeIPResult_t& pInfo)
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		ulong local11 = 0
		ulong local13 = 0
		System.UInt16[] local15 = new System.UInt16[8]
		local15[0] = local15
		local15[0] = local15
		local15[0] = local15
		local15[0] = local15
		local15[1] = local15
		local15[1] = local15
		local15[1] = local15
		local15[1] = local15
		pInfo.m_eResult = local12
		pInfo.m_identity.m_reserved = local11
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamGameServerNetworkingSockets
	static Steamworks.HSteamListenSocket CreateListenSocketP2PFakeIP(System.Int32 idxFakePort, System.Int32 nOptions, Steamworks.SteamNetworkingConfigValue_t[] pOptions)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableGameServer()
		System.IntPtr m_pSteamNetworkingSockets = Steamworks.CSteamGameServerAPIContext.m_pSteamNetworkingSockets
		nOptions = idxFakePort
		return constant13


