Type: PlayersFailedToRespond


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond
	System.Void Invoke()
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_1812903D2
        endif
		System.Int64 local5 = 0xFFFF

		if ( != local5)
            goto INSN_1812902EF
        endif
		throw new System.ExecutionEngineException()

		INSN_1812902EF:

		if (local6 == 0)
            goto INSN_18129030F
        endif

		if ( != 0)
            goto INSN_1812903AA
        endif

		INSN_18129030F:

		if ( == 0)
            goto INSN_1812903AA
        endif

		if ( == local5)
            goto INSN_1812903AA
        endif
		  = local6.

		if (this != 1)
            goto INSN_1812903AA
        endif

		if ( == 0)
            goto INSN_1812903AA
        endif

		if (local6 == 0)
            goto INSN_18129036B
        endif

		if (local6 == 0)
            goto INSN_181290364
        endif

		INSN_181290364:

		INSN_18129036B:

		if (local6 == 0)
            goto INSN_18129038B
        endif

		INSN_18129038B:
		local6 += local6

		INSN_1812903AA:
		local4 += 1

		INSN_1812903D2:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond
	System.IAsyncResult BeginInvoke(System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/PlayersFailedToRespond
	System.Void EndInvoke(System.IAsyncResult result)


