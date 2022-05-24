Type: ISteamMatchmakingPingResponse


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse
	System.Void .ctor(Steamworks.ISteamMatchmakingPingResponse/ServerResponded onServerResponded, Steamworks.ISteamMatchmakingPingResponse/ServerFailedToRespond onServerFailedToRespond)

		base..ctor()

		if (onServerResponded != 0)

		    if (onServerFailedToRespond != 0)
		        Steamworks.ISteamMatchmakingPingResponse.m_ServerResponded = onServerResponded
		         += 8
		        Steamworks.ISteamMatchmakingPingResponse.m_ServerResponded = onServerFailedToRespond
		        Steamworks.ISteamMatchmakingPingResponse/VTable vTable = new Steamworks.ISteamMatchmakingPingResponse/VTable()

		        vTable.FlushToDisk()
		        Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded internalServerResponded = new Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded()
		        internalServerResponded.method_ptr = InternalOnServerResponded
		        internalServerResponded.method = InternalOnServerResponded
		        vTable.m_VTServerResponded = internalServerResponded
		        Steamworks.ISteamMatchmakingPingResponse/InternalServerFailedToRespond internalServerFailedToRespond = new Steamworks.ISteamMatchmakingPingResponse/InternalServerFailedToRespond()
		        internalServerFailedToRespond.method_ptr = InternalOnServerFailedToRespond
		        internalServerFailedToRespond.method = InternalOnServerFailedToRespond
		        vTable.m_VTServerFailedToRespond = internalServerFailedToRespond
		        this.m_VTable = vTable

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'VTable' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)

		        System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(int32) //(Int32 cb)
		        Steamworks.ISteamMatchmakingPingResponse/VTable m_VTable = this.m_VTable
		        ulong local17 = 0
		        this.m_pVTable = intPtr

		        System.Runtime.InteropServices.Marshal.StructureToPtr<Steamworks.ISteamMatchmakingPingResponse/VTable>(m_VTable, intPtr, local17) //(T structure, IntPtr ptr, Boolean fDeleteOld)
		        System.IntPtr m_pVTable = this.m_pVTable
		        System.Int32 3 = 3

		        System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(m_pVTable, 3) //(Object value, GCHandleType type)
		        this.m_pGCHandle = gCHandle
		        return
		    endif
            
		    System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		    argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse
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
            goto INSN_184F0E672
        endif

		.Free()

		INSN_184F0E672:

		[instruction error - managed method being called is null]

		if (constant14 != 0)
            goto INSN_184F0E69D
        endif
		return

		INSN_184F0E69D:



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse
	static System.Void InternalOnServerResponded(System.IntPtr thisptr, Steamworks.gameserveritem_t server)
		Steamworks.ISteamMatchmakingPingResponse/ServerResponded m_ServerResponded = Steamworks.ISteamMatchmakingPingResponse.m_ServerResponded

		m_ServerResponded.Invoke(server) //(gameserveritem_t server)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse
	static System.Void InternalOnServerFailedToRespond(System.IntPtr thisptr)
		Steamworks.ISteamMatchmakingPingResponse/ServerFailedToRespond m_ServerFailedToRespond = Steamworks.ISteamMatchmakingPingResponse.m_ServerFailedToRespond
		System.Delegate[] delegates = m_ServerFailedToRespond.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_184F0E852
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_184F0E76F
        endif
		throw new System.ExecutionEngineException()

		INSN_184F0E76F:

		if (local7 == 0)
            goto INSN_184F0E78F
        endif

		if ( != 0)
            goto INSN_184F0E82A
        endif

		INSN_184F0E78F:

		if ( == 0)
            goto INSN_184F0E82A
        endif

		if ( == local6)
            goto INSN_184F0E82A
        endif
		  = local7.

		if (constant5 != 1)
            goto INSN_184F0E82A
        endif

		if ( == 0)
            goto INSN_184F0E82A
        endif

		if (local7 == 0)
            goto INSN_184F0E7EB
        endif

		if (local7 == 0)
            goto INSN_184F0E7E4
        endif

		INSN_184F0E7E4:

		INSN_184F0E7EB:

		if (local7 == 0)
            goto INSN_184F0E80B
        endif

		INSN_184F0E80B:
		local7 += local7

		INSN_184F0E82A:
		local5 += 1

		INSN_184F0E852:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse
	static System.IntPtr op_Explicit(Steamworks.ISteamMatchmakingPingResponse that)

		System.IntPtr intPtr = .AddrOfPinnedObject()
		return intPtr
		throw new System.NullReferenceException()


