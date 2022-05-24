Type: ISteamMatchmakingPlayersResponse


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse
	System.Void .ctor(Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList onAddPlayerToList, Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond onPlayersFailedToRespond, Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete onPlayersRefreshComplete)

		base..ctor()

		if (onAddPlayerToList != 0)

		    if (onPlayersFailedToRespond != 0)

		        if (onPlayersRefreshComplete != 0)
		            Steamworks.ISteamMatchmakingPlayersResponse.m_AddPlayerToList = onAddPlayerToList
		             += 8
		            Steamworks.ISteamMatchmakingPlayersResponse.m_AddPlayerToList = onPlayersFailedToRespond
		             += 16
		            Steamworks.ISteamMatchmakingPlayersResponse.m_AddPlayerToList = onPlayersRefreshComplete
		            Steamworks.ISteamMatchmakingPlayersResponse/VTable vTable = new Steamworks.ISteamMatchmakingPlayersResponse/VTable()

		            vTable..ctor()
		            Steamworks.ISteamMatchmakingPlayersResponse/InternalAddPlayerToList internalAddPlayerToList = new Steamworks.ISteamMatchmakingPlayersResponse/InternalAddPlayerToList()
		            ulong local8 = 0
		            internalAddPlayerToList.method_ptr = InternalOnAddPlayerToList
		            internalAddPlayerToList.method = InternalOnAddPlayerToList
		            internalAddPlayerToList.m_target = local8
		            vTable.m_VTAddPlayerToList = internalAddPlayerToList
		            Steamworks.ISteamMatchmakingPlayersResponse/InternalPlayersFailedToRespond internalPlayersFailedToRespond = new Steamworks.ISteamMatchmakingPlayersResponse/InternalPlayersFailedToRespond()
		            internalPlayersFailedToRespond.method_ptr = InternalOnPlayersFailedToRespond
		            internalPlayersFailedToRespond.method = InternalOnPlayersFailedToRespond
		            internalPlayersFailedToRespond.m_target = local8
		            vTable.m_VTPlayersFailedToRespond = internalPlayersFailedToRespond
		            Steamworks.ISteamMatchmakingPlayersResponse/InternalPlayersRefreshComplete internalPlayersRefreshComplete = new Steamworks.ISteamMatchmakingPlayersResponse/InternalPlayersRefreshComplete()
		            internalPlayersRefreshComplete.method_ptr = InternalOnPlayersRefreshComplete
		            internalPlayersRefreshComplete.method = InternalOnPlayersRefreshComplete
		            internalPlayersRefreshComplete.m_target = local8
		            vTable.m_VTPlayersRefreshComplete = internalPlayersRefreshComplete
		            this.m_VTable = vTable

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'VTable' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)

		            System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(int32) //(Int32 cb)
		            Steamworks.ISteamMatchmakingPlayersResponse/VTable m_VTable = this.m_VTable
		            ulong local21 = 0
		            this.m_pVTable = intPtr

		            System.Runtime.InteropServices.Marshal.StructureToPtr<Steamworks.ISteamMatchmakingPlayersResponse/VTable>(m_VTable, intPtr, local21) //(T structure, IntPtr ptr, Boolean fDeleteOld)
		            System.IntPtr m_pVTable = this.m_pVTable
		            System.Int32 3 = 3

		            System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(m_pVTable, 3) //(Object value, GCHandleType type)
		            this.m_pGCHandle = gCHandle
		            return
		        endif
                
		        System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		        argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse
	System.Void Finalize()
		ulong local2 = 0
		ulong local4 = 0
		System.IntPtr m_pVTable = this.m_pVTable

		System.Boolean boolean = System.IntPtr.op_Inequality(m_pVTable, local4) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    System.IntPtr m_pVTable2 = this.m_pVTable

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(m_pVTable2) //(IntPtr hglobal)
		endif
        

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_1837536E2
        endif

		.Free()

		INSN_1837536E2:

		[instruction error - managed method being called is null]

		if (constant14 != 0)
            goto INSN_18375370D
        endif
		return

		INSN_18375370D:



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse
	static System.Void InternalOnAddPlayerToList(System.IntPtr thisptr, System.IntPtr pchName, System.Int32 nScore, System.Single flTimePlayed)
		Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList m_AddPlayerToList = Steamworks.ISteamMatchmakingPlayersResponse.m_AddPlayerToList

		System.String string = Steamworks.InteropHelp.PtrToStringUTF8(pchName) //(IntPtr nativeUtf8)

		m_AddPlayerToList.Invoke(string, nScore, flTimePlayed) //(String pchName, Int32 nScore, Single flTimePlayed)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse
	static System.Void InternalOnPlayersFailedToRespond(System.IntPtr thisptr)
		Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond m_PlayersFailedToRespond = Steamworks.ISteamMatchmakingPlayersResponse.m_PlayersFailedToRespond
		System.Delegate[] delegates = m_PlayersFailedToRespond.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_183753952
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_18375386F
        endif
		throw new System.ExecutionEngineException()

		INSN_18375386F:

		if (local7 == 0)
            goto INSN_18375388F
        endif

		if ( != 0)
            goto INSN_18375392A
        endif

		INSN_18375388F:

		if ( == 0)
            goto INSN_18375392A
        endif

		if ( == local6)
            goto INSN_18375392A
        endif
		  = local7.

		if (constant5 != 1)
            goto INSN_18375392A
        endif

		if ( == 0)
            goto INSN_18375392A
        endif

		if (local7 == 0)
            goto INSN_1837538EB
        endif

		if (local7 == 0)
            goto INSN_1837538E4
        endif

		INSN_1837538E4:

		INSN_1837538EB:

		if (local7 == 0)
            goto INSN_18375390B
        endif

		INSN_18375390B:
		local7 += local7

		INSN_18375392A:
		local5 += 1

		INSN_183753952:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse
	static System.Void InternalOnPlayersRefreshComplete(System.IntPtr thisptr)
		Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete m_PlayersRefreshComplete = Steamworks.ISteamMatchmakingPlayersResponse.m_PlayersRefreshComplete
		System.Delegate[] delegates = m_PlayersRefreshComplete.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_183753B12
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_183753A2F
        endif
		throw new System.ExecutionEngineException()

		INSN_183753A2F:

		if (local7 == 0)
            goto INSN_183753A4F
        endif

		if ( != 0)
            goto INSN_183753AEA
        endif

		INSN_183753A4F:

		if ( == 0)
            goto INSN_183753AEA
        endif

		if ( == local6)
            goto INSN_183753AEA
        endif
		  = local7.

		if (constant5 != 1)
            goto INSN_183753AEA
        endif

		if ( == 0)
            goto INSN_183753AEA
        endif

		if (local7 == 0)
            goto INSN_183753AAB
        endif

		if (local7 == 0)
            goto INSN_183753AA4
        endif

		INSN_183753AA4:

		INSN_183753AAB:

		if (local7 == 0)
            goto INSN_183753ACB
        endif

		INSN_183753ACB:
		local7 += local7

		INSN_183753AEA:
		local5 += 1

		INSN_183753B12:
		return
		throw new System.NullReferenceException()


