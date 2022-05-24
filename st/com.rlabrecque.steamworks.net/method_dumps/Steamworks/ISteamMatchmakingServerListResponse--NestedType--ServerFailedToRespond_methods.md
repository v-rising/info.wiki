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
            goto INSN_18375B5E6
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_18375B4CE
        endif
		throw new System.ExecutionEngineException()

		INSN_18375B4CE:

		if (local8 == 0)
            goto INSN_18375B4FF
        endif

		if ( != 2)
            goto INSN_18375B4EA
        endif

		INSN_18375B4EA:

		INSN_18375B4FF:

		if ( == 0)
            goto INSN_18375B5B3
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_18375B4EA
        endif
		  = local9.

		if (constant7 != 1)
            goto INSN_18375B4EA
        endif

		if ( == 0)
            goto INSN_18375B4EA
        endif

		if (local9 == 0)
            goto INSN_18375B563
        endif

		if (local9 == 0)
            goto INSN_18375B55C
        endif

		INSN_18375B55C:

		INSN_18375B563:

		if (local9 == 0)
            goto INSN_18375B58C
        endif

		INSN_18375B58C:
		local9 += local9

		INSN_18375B5B3:
		local6 += 1
		System.Int64 local10 = 0xFFFF

		INSN_18375B5E6:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
	System.IAsyncResult BeginInvoke(Steamworks.HServerListRequest hRequest, System.Int32 iServer, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/ServerFailedToRespond
	System.Void EndInvoke(System.IAsyncResult result)


