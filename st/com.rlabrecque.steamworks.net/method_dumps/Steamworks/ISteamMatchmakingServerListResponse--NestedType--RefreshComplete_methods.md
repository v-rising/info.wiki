Type: RefreshComplete


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete
	System.Void Invoke(Steamworks.HServerListRequest hRequest, Steamworks.EMatchMakingServerResponse response)
		System.Delegate[] delegates = this.delegates
		System.Int32 local4 = response.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_18375B5E6
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18375B4CE
        endif
		throw new System.ExecutionEngineException()

		INSN_18375B4CE:

		if (local9 == 0)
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
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_18375B4EA
        endif
		  = local10.

		if (constant7 != 1)
            goto INSN_18375B4EA
        endif

		if ( == 0)
            goto INSN_18375B4EA
        endif

		if (local10 == 0)
            goto INSN_18375B563
        endif

		if (local10 == 0)
            goto INSN_18375B55C
        endif

		INSN_18375B55C:

		INSN_18375B563:

		if (local10 == 0)
            goto INSN_18375B58C
        endif

		INSN_18375B58C:
		local10 += local10

		INSN_18375B5B3:
		local7 += 1
		System.Int64 local11 = 0xFFFF

		INSN_18375B5E6:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete
	System.IAsyncResult BeginInvoke(Steamworks.HServerListRequest hRequest, Steamworks.EMatchMakingServerResponse response, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingServerListResponse/RefreshComplete
	System.Void EndInvoke(System.IAsyncResult result)


