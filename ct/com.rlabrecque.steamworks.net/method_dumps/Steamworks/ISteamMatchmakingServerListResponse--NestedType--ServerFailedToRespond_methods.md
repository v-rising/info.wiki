Type: ServerFailedToRespond


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
	System.Void Invoke(Steamworks.HServerListRequest hRequest, System.Int32 iServer)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_184F16B56
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_184F16A3E
        endif
		throw new System.ExecutionEngineException()

		INSN_184F16A3E:

		if (local8 == 0)
            goto INSN_184F16A6F
        endif

		if ( != 2)
            goto INSN_184F16A5A
        endif

		INSN_184F16A5A:

		INSN_184F16A6F:

		if ( == 0)
            goto INSN_184F16B23
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_184F16A5A
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_184F16A5A
        endif

		if ( == 0)
            goto INSN_184F16A5A
        endif

		if (local9 == 0)
            goto INSN_184F16AD3
        endif

		if (local9 == 0)
            goto INSN_184F16ACC
        endif

		INSN_184F16ACC:

		INSN_184F16AD3:

		if (local9 == 0)
            goto INSN_184F16AFC
        endif

		INSN_184F16AFC:
		local9 += local9

		INSN_184F16B23:
		local6 += 1
		System.Int64 local10 = 0xFFFF

		INSN_184F16B56:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
	System.IAsyncResult BeginInvoke(Steamworks.HServerListRequest hRequest, System.Int32 iServer, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
	System.Void EndInvoke(System.IAsyncResult result)


