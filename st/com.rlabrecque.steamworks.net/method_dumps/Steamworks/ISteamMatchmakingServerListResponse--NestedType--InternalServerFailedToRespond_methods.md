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
            goto INSN_18375544B
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_18375532E
        endif
		throw new System.ExecutionEngineException()

		INSN_18375532E:

		if (local10 == 0)
            goto INSN_183755357
        endif

		if ( != 3)
            goto INSN_18375540D
        endif

		INSN_183755357:

		if ( == 0)
            goto INSN_18375540D
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_18375540D
        endif
		  = local11.

		if (thisptr != 1)
            goto INSN_18375540D
        endif

		if (constant9 == 0)
            goto INSN_1837553CA
        endif

		if (constant9 == 0)
            goto INSN_1837553C3
        endif

		INSN_1837553C3:

		INSN_1837553CA:

		if (constant9 == 0)
            goto INSN_1837553F6
        endif

		INSN_1837553F6:

		INSN_18375540D:
		local7 += 1

		INSN_18375544B:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond
	System.IAsyncResult BeginInvoke(System.IntPtr thisptr, Steamworks.HServerListRequest hRequest, System.Int32 iServer, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/InternalServerFailedToRespond
	System.Void EndInvoke(System.IAsyncResult result)


