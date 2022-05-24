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
            goto INSN_184F0EC52
        endif

		.Free()

		INSN_184F0EC52:

		[instruction error - managed method being called is null]

		if (constant14 != 0)
            goto INSN_184F0EC7D
        endif
		return

		INSN_184F0EC7D:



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
            goto INSN_184F0EEC2
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_184F0EDDF
        endif
		throw new System.ExecutionEngineException()

		INSN_184F0EDDF:

		if (local7 == 0)
            goto INSN_184F0EDFF
        endif

		if ( != 0)
            goto INSN_184F0EE9A
        endif

		INSN_184F0EDFF:

		if ( == 0)
            goto INSN_184F0EE9A
        endif

		if ( == local6)
            goto INSN_184F0EE9A
        endif
		  = local7.

		if (constant5 != 1)
            goto INSN_184F0EE9A
        endif

		if ( == 0)
            goto INSN_184F0EE9A
        endif

		if (local7 == 0)
            goto INSN_184F0EE5B
        endif

		if (local7 == 0)
            goto INSN_184F0EE54
        endif

		INSN_184F0EE54:

		INSN_184F0EE5B:

		if (local7 == 0)
            goto INSN_184F0EE7B
        endif

		INSN_184F0EE7B:
		local7 += local7

		INSN_184F0EE9A:
		local5 += 1

		INSN_184F0EEC2:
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
            goto INSN_184F0F082
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_184F0EF9F
        endif
		throw new System.ExecutionEngineException()

		INSN_184F0EF9F:

		if (local7 == 0)
            goto INSN_184F0EFBF
        endif

		if ( != 0)
            goto INSN_184F0F05A
        endif

		INSN_184F0EFBF:

		if ( == 0)
            goto INSN_184F0F05A
        endif

		if ( == local6)
            goto INSN_184F0F05A
        endif
		  = local7.

		if (constant5 != 1)
            goto INSN_184F0F05A
        endif

		if ( == 0)
            goto INSN_184F0F05A
        endif

		if (local7 == 0)
            goto INSN_184F0F01B
        endif

		if (local7 == 0)
            goto INSN_184F0F014
        endif

		INSN_184F0F014:

		INSN_184F0F01B:

		if (local7 == 0)
            goto INSN_184F0F03B
        endif

		INSN_184F0F03B:
		local7 += local7

		INSN_184F0F05A:
		local5 += 1

		INSN_184F0F082:
		return
		throw new System.NullReferenceException()


