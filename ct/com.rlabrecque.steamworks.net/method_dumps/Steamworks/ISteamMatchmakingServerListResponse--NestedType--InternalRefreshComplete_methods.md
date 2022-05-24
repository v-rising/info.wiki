Type: InternalRefreshComplete


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalRefreshComplete
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalRefreshComplete
	System.Void Invoke(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, Steamworks.EMatchMakingServerResponse response)
		System.Delegate[] delegates = this.delegates
		System.Int32 local5 = response.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        
		ulong local8 = 0

		if (local7 == 0)
            goto INSN_184F109BB
        endif
		System.Int64 local10 = 0xFFFF

		if ( != local10)
            goto INSN_184F1089E
        endif
		throw new System.ExecutionEngineException()

		INSN_184F1089E:

		if (local11 == 0)
            goto INSN_184F108C7
        endif

		if ( != 3)
            goto INSN_184F1097D
        endif

		INSN_184F108C7:

		if ( == 0)
            goto INSN_184F1097D
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_184F1097D
        endif
		  = local12.

		if (thisptr != 1)
            goto INSN_184F1097D
        endif

		if (constant9 == 0)
            goto INSN_184F1093A
        endif

		if (constant9 == 0)
            goto INSN_184F10933
        endif

		INSN_184F10933:

		INSN_184F1093A:

		if (constant9 == 0)
            goto INSN_184F10966
        endif

		INSN_184F10966:

		INSN_184F1097D:
		local8 += 1

		INSN_184F109BB:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalRefreshComplete
	System.IAsyncResult BeginInvoke(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, Steamworks.EMatchMakingServerResponse response, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalRefreshComplete
	System.Void EndInvoke(System.IAsyncResult result)


