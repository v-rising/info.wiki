Type: ISteamMatchmakingRulesResponse


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse
	System.Void .ctor(Steamworks.ISteamMatchmakingRulesResponse/RulesResponded onRulesResponded, Steamworks.ISteamMatchmakingRulesResponse/RulesFailedToRespond onRulesFailedToRespond, Steamworks.ISteamMatchmakingRulesResponse/RulesRefreshComplete onRulesRefreshComplete)

		base..ctor()

		if (onRulesResponded != 0)

		    if (onRulesFailedToRespond != 0)

		        if (onRulesRefreshComplete != 0)
		            Steamworks.ISteamMatchmakingRulesResponse.m_RulesResponded = onRulesResponded
		             += 8
		            Steamworks.ISteamMatchmakingRulesResponse.m_RulesResponded = onRulesFailedToRespond
		             += 16
		            Steamworks.ISteamMatchmakingRulesResponse.m_RulesResponded = onRulesRefreshComplete
		            Steamworks.ISteamMatchmakingRulesResponse/VTable vTable = new Steamworks.ISteamMatchmakingRulesResponse/VTable()

		            vTable..ctor()
		            Steamworks.ISteamMatchmakingRulesResponse/InternalRulesResponded internalRulesResponded = new Steamworks.ISteamMatchmakingRulesResponse/InternalRulesResponded()
		            ulong local8 = 0
		            internalRulesResponded.method_ptr = InternalOnRulesResponded
		            internalRulesResponded.method = InternalOnRulesResponded
		            internalRulesResponded.m_target = local8
		            vTable.m_VTRulesResponded = internalRulesResponded
		            Steamworks.ISteamMatchmakingRulesResponse/InternalRulesFailedToRespond internalRulesFailedToRespond = new Steamworks.ISteamMatchmakingRulesResponse/InternalRulesFailedToRespond()
		            internalRulesFailedToRespond.method_ptr = InternalOnRulesFailedToRespond
		            internalRulesFailedToRespond.method = InternalOnRulesFailedToRespond
		            internalRulesFailedToRespond.m_target = local8
		            vTable.m_VTRulesFailedToRespond = internalRulesFailedToRespond
		            Steamworks.ISteamMatchmakingRulesResponse/InternalRulesRefreshComplete internalRulesRefreshComplete = new Steamworks.ISteamMatchmakingRulesResponse/InternalRulesRefreshComplete()
		            internalRulesRefreshComplete.method_ptr = InternalOnRulesRefreshComplete
		            internalRulesRefreshComplete.method = InternalOnRulesRefreshComplete
		            internalRulesRefreshComplete.m_target = local8
		            vTable.m_VTRulesRefreshComplete = internalRulesRefreshComplete
		            this.m_VTable = vTable

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'VTable' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)

		            System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(int32) //(Int32 cb)
		            Steamworks.ISteamMatchmakingRulesResponse/VTable m_VTable = this.m_VTable
		            ulong local21 = 0
		            this.m_pVTable = intPtr

		            System.Runtime.InteropServices.Marshal.StructureToPtr<Steamworks.ISteamMatchmakingRulesResponse/VTable>(m_VTable, intPtr, local21) //(T structure, IntPtr ptr, Boolean fDeleteOld)
		            System.IntPtr m_pVTable = this.m_pVTable
		            System.Int32 3 = 3

		            System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(m_pVTable, 3) //(Object value, GCHandleType type)
		            this.m_pGCHandle = gCHandle
		            return
		        endif
                
		        System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		        argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse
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
            goto INSN_183753F02
        endif

		.Free()

		INSN_183753F02:

		[instruction error - managed method being called is null]

		if (constant14 != 0)
            goto INSN_183753F2D
        endif
		return

		INSN_183753F2D:



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse
	static System.Void InternalOnRulesResponded(System.IntPtr thisptr, System.IntPtr pchRule, System.IntPtr pchValue)
		Steamworks.ISteamMatchmakingRulesResponse/RulesResponded m_RulesResponded = Steamworks.ISteamMatchmakingRulesResponse.m_RulesResponded

		System.String string = Steamworks.InteropHelp.PtrToStringUTF8(pchRule) //(IntPtr nativeUtf8)
		pchRule = pchValue

		System.String string2 = Steamworks.InteropHelp.PtrToStringUTF8(pchRule) //(IntPtr nativeUtf8)

		m_RulesResponded.Invoke(string, string2) //(String pchRule, String pchValue)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse
	static System.Void InternalOnRulesFailedToRespond(System.IntPtr thisptr)
		Steamworks.ISteamMatchmakingRulesResponse/RulesFailedToRespond m_RulesFailedToRespond = Steamworks.ISteamMatchmakingRulesResponse.m_RulesFailedToRespond
		System.Delegate[] delegates = m_RulesFailedToRespond.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_1837540E2
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_183753FFF
        endif
		throw new System.ExecutionEngineException()

		INSN_183753FFF:

		if (local7 == 0)
            goto INSN_18375401F
        endif

		if ( != 0)
            goto INSN_1837540BA
        endif

		INSN_18375401F:

		if ( == 0)
            goto INSN_1837540BA
        endif

		if ( == local6)
            goto INSN_1837540BA
        endif
		  = local7.

		if (constant5 != 1)
            goto INSN_1837540BA
        endif

		if ( == 0)
            goto INSN_1837540BA
        endif

		if (local7 == 0)
            goto INSN_18375407B
        endif

		if (local7 == 0)
            goto INSN_183754074
        endif

		INSN_183754074:

		INSN_18375407B:

		if (local7 == 0)
            goto INSN_18375409B
        endif

		INSN_18375409B:
		local7 += local7

		INSN_1837540BA:
		local5 += 1

		INSN_1837540E2:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse
	static System.Void InternalOnRulesRefreshComplete(System.IntPtr thisptr)
		Steamworks.ISteamMatchmakingRulesResponse/RulesRefreshComplete m_RulesRefreshComplete = Steamworks.ISteamMatchmakingRulesResponse.m_RulesRefreshComplete
		System.Delegate[] delegates = m_RulesRefreshComplete.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_1837542A2
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_1837541BF
        endif
		throw new System.ExecutionEngineException()

		INSN_1837541BF:

		if (local7 == 0)
            goto INSN_1837541DF
        endif

		if ( != 0)
            goto INSN_18375427A
        endif

		INSN_1837541DF:

		if ( == 0)
            goto INSN_18375427A
        endif

		if ( == local6)
            goto INSN_18375427A
        endif
		  = local7.

		if (constant5 != 1)
            goto INSN_18375427A
        endif

		if ( == 0)
            goto INSN_18375427A
        endif

		if (local7 == 0)
            goto INSN_18375423B
        endif

		if (local7 == 0)
            goto INSN_183754234
        endif

		INSN_183754234:

		INSN_18375423B:

		if (local7 == 0)
            goto INSN_18375425B
        endif

		INSN_18375425B:
		local7 += local7

		INSN_18375427A:
		local5 += 1

		INSN_1837542A2:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse
	static System.IntPtr op_Explicit(Steamworks.ISteamMatchmakingRulesResponse that)

		System.IntPtr intPtr = .AddrOfPinnedObject()
		return intPtr
		throw new System.NullReferenceException()


