Type: ISteamMatchmakingServerListResponse


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse
	System.Void .ctor(Steamworks.ISteamMatchmakingServerListResponse/ServerResponded onServerResponded, Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond onServerFailedToRespond, Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete onRefreshComplete)

		base..ctor()

		if (onServerResponded != 0)

		    if (onServerFailedToRespond != 0)

		        if (onRefreshComplete != 0)
		            Steamworks.ISteamMatchmakingServerListResponse.m_ServerResponded = onServerResponded
		             += 8
		            Steamworks.ISteamMatchmakingServerListResponse.m_ServerResponded = onServerFailedToRespond
		             += 16
		            Steamworks.ISteamMatchmakingServerListResponse.m_ServerResponded = onRefreshComplete
		            Steamworks.ISteamMatchmakingServerListResponse/VTable vTable = new Steamworks.ISteamMatchmakingServerListResponse/VTable()

		            vTable..ctor()
		            Steamworks.ISteamMatchmakingServerListResponse/InternalServerResponded internalServerResponded = new Steamworks.ISteamMatchmakingServerListResponse/InternalServerResponded()
		            ulong local8 = 0
		            internalServerResponded.method_ptr = InternalOnServerResponded
		            internalServerResponded.method = InternalOnServerResponded
		            internalServerResponded.m_target = local8
		            vTable.m_VTServerResponded = internalServerResponded
		            Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond internalServerFailedToRespond = new Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond()
		            internalServerFailedToRespond.method_ptr = InternalOnServerFailedToRespond
		            internalServerFailedToRespond.method = InternalOnServerFailedToRespond
		            internalServerFailedToRespond.m_target = local8
		            vTable.m_VTServerFailedToRespond = internalServerFailedToRespond
		            Steamworks.ISteamMatchmakingServerListResponse/InternalRefreshComplete internalRefreshComplete = new Steamworks.ISteamMatchmakingServerListResponse/InternalRefreshComplete()
		            internalRefreshComplete.method_ptr = InternalOnRefreshComplete
		            internalRefreshComplete.method = InternalOnRefreshComplete
		            internalRefreshComplete.m_target = local8
		            vTable.m_VTRefreshComplete = internalRefreshComplete
		            this.m_VTable = vTable

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'VTable' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)

		            System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(int32) //(Int32 cb)
		            Steamworks.ISteamMatchmakingServerListResponse/VTable m_VTable = this.m_VTable
		            ulong local21 = 0
		            this.m_pVTable = intPtr

		            System.Runtime.InteropServices.Marshal.StructureToPtr<Steamworks.ISteamMatchmakingServerListResponse/VTable>(m_VTable, intPtr, local21) //(T structure, IntPtr ptr, Boolean fDeleteOld)
		            System.IntPtr m_pVTable = this.m_pVTable
		            System.Int32 3 = 3

		            System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(m_pVTable, 3) //(Object value, GCHandleType type)
		            this.m_pGCHandle = gCHandle
		            return
		        endif
                
		        System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		        argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse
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
            goto INSN_184F0FC92
        endif

		.Free()

		INSN_184F0FC92:

		[instruction error - managed method being called is null]

		if (constant14 != 0)
            goto INSN_184F0FCBD
        endif
		return

		INSN_184F0FCBD:



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse
	static System.Void InternalOnServerResponded(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, System.Int32 iServer)
		Steamworks.ISteamMatchmakingServerListResponse/ServerResponded m_ServerResponded = Steamworks.ISteamMatchmakingServerListResponse.m_ServerResponded

		m_ServerResponded.Invoke(hRequest, iServer) //(HServerListRequest hRequest, Int32 iServer)

		Steamworks.CallbackDispatcher.ExceptionHandler()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse
	static System.Void InternalOnServerFailedToRespond(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, System.Int32 iServer)
		Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond m_ServerFailedToRespond = Steamworks.ISteamMatchmakingServerListResponse.m_ServerFailedToRespond

		m_ServerFailedToRespond.Invoke(hRequest, iServer) //(HServerListRequest hRequest, Int32 iServer)

		Steamworks.CallbackDispatcher.ExceptionHandler()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse
	static System.Void InternalOnRefreshComplete(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, Steamworks.EMatchMakingServerResponse response)
		System.Int32 local4 = response.value__
		Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete m_RefreshComplete = Steamworks.ISteamMatchmakingServerListResponse.m_RefreshComplete

		m_RefreshComplete.Invoke()

		Steamworks.CallbackDispatcher.ExceptionHandler()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse
	static System.IntPtr op_Explicit(Steamworks.ISteamMatchmakingServerListResponse that)

		System.IntPtr intPtr = .AddrOfPinnedObject()
		return intPtr
		throw new System.NullReferenceException()


