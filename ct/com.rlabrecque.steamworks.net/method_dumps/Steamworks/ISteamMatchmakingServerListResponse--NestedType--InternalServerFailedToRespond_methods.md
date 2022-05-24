Type: InternalServerFailedToRespond


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond
	System.Void Invoke(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, System.Int32 iServer)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_184F109BB
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_184F1089E
        endif
		throw new System.ExecutionEngineException()

		INSN_184F1089E:

		if (local10 == 0)
            goto INSN_184F108C7
        endif

		if ( != 3)
            goto INSN_184F1097D
        endif

		INSN_184F108C7:

		if ( == 0)
            goto INSN_184F1097D
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_184F1097D
        endif
		  = local11.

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
		local7 += 1

		INSN_184F109BB:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond
	System.IAsyncResult BeginInvoke(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, System.Int32 iServer, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond
	System.Void EndInvoke(System.IAsyncResult result)


