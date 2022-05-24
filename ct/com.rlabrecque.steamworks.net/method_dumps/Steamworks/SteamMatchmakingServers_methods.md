Type: SteamMatchmakingServers


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static Steamworks.HServerListRequest RequestInternetServerList(Steamworks.AppId_t iApp, Steamworks.MatchMakingKeyValuePair_t[] ppchFilters, System.UInt32 nFilters, Steamworks.ISteamMatchmakingServerListResponse pRequestServersResponse)
		System.UInt32 local4 = iApp.m_AppId
		ulong local5 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers
		Steamworks.MMKVPMarshaller mMKVPMarshaller = new Steamworks.MMKVPMarshaller()

		mMKVPMarshaller..ctor(ppchFilters) //(MatchMakingKeyValuePair_t[] filters)

		System.IntPtr intPtr = .AddrOfPinnedObject()
		return constant18
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static Steamworks.HServerListRequest RequestLANServerList(Steamworks.AppId_t iApp, Steamworks.ISteamMatchmakingServerListResponse pRequestServersResponse)
		System.UInt32 local2 = iApp.m_AppId
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers

		System.IntPtr intPtr = .AddrOfPinnedObject()
		return constant15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static System.Void ReleaseRequest(Steamworks.HServerListRequest hServerListRequest)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static Steamworks.gameserveritem_t GetServerDetails(Steamworks.HServerListRequest hRequest, System.Int32 iServer)

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'gameserveritem_t' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure({'constant16' (constant value of type System.IntPtr)}, typeFromHandle) //(IntPtr ptr, Type structureType)

		if (object != 0)
            goto INSN_184F1DC88
        endif
		return object

		INSN_184F1DC88:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local16 = 0

		if (object != 0)
            goto INSN_184F1DC78
        endif



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static System.Void CancelQuery(Steamworks.HServerListRequest hRequest)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static System.Boolean IsRefreshing(Steamworks.HServerListRequest hRequest)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers
		System.Boolean local11 = constant10 != 0
		return local11



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static System.Int32 GetServerCount(Steamworks.HServerListRequest hRequest)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers
		return constant10



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static Steamworks.HServerQuery PingServer(System.UInt32 unIP, System.UInt16 usPort, Steamworks.ISteamMatchmakingPingResponse pRequestServersResponse)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers

		System.IntPtr intPtr = .AddrOfPinnedObject()
		return constant15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static Steamworks.HServerQuery ServerRules(System.UInt32 unIP, System.UInt16 usPort, Steamworks.ISteamMatchmakingRulesResponse pRequestServersResponse)
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers

		System.IntPtr intPtr = .AddrOfPinnedObject()
		return constant15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamMatchmakingServers
	static System.Void CancelServerQuery(Steamworks.HServerQuery hServerQuery)
		System.Int32 local1 = hServerQuery.m_HServerQuery
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamMatchmakingServers = Steamworks.CSteamAPIContext.m_pSteamMatchmakingServers
		return


