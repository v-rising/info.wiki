Type: PlayersRefreshComplete


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete
	System.Void Invoke()
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_18358D7D2
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_18358D6EF
        endif
		throw new System.ExecutionEngineException()

		INSN_18358D6EF:

		if (local6 == 0)
            goto INSN_18358D70F
        endif

		if ( != 0)
            goto INSN_18358D7AA
        endif

		INSN_18358D70F:

		if ( == 0)
            goto INSN_18358D7AA
        endif

		if ( == local5)
            goto INSN_18358D7AA
        endif
		  = local6.

		if (this != 1)
            goto INSN_18358D7AA
        endif

		if ( == 0)
            goto INSN_18358D7AA
        endif

		if (local6 == 0)
            goto INSN_18358D76B
        endif

		if (local6 == 0)
            goto INSN_18358D764
        endif

		INSN_18358D764:

		INSN_18358D76B:

		if (local6 == 0)
            goto INSN_18358D78B
        endif

		INSN_18358D78B:
		local6 += local6

		INSN_18358D7AA:
		local4 += 1

		INSN_18358D7D2:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete
	System.IAsyncResult BeginInvoke(System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersRefreshComplete
	System.Void EndInvoke(System.IAsyncResult result)


