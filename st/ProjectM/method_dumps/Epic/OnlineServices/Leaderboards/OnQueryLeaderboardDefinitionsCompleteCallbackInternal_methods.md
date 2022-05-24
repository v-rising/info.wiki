Type: OnQueryLeaderboardDefinitionsCompleteCallbackInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal
	System.Void Invoke(System.IntPtr data)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_18187BC64
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_18187BB6E
        endif
		throw new System.ExecutionEngineException()

		INSN_18187BB6E:

		if (local7 == 0)
            goto INSN_18187BB91
        endif

		if ( != 1)
            goto INSN_18187BC39
        endif

		INSN_18187BB91:

		if ( == 0)
            goto INSN_18187BC39
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_18187BC39
        endif
		  = local8.

		if (data != 1)
            goto INSN_18187BC39
        endif

		if ( == 0)
            goto INSN_18187BC39
        endif

		if (local8 == 0)
            goto INSN_18187BBF4
        endif

		if (local8 == 0)
            goto INSN_18187BBED
        endif

		INSN_18187BBED:

		INSN_18187BBF4:

		if (local8 == 0)
            goto INSN_18187BC17
        endif

		INSN_18187BC17:
		local8 += local8

		INSN_18187BC39:
		local5 += 1
		System.Int64 local9 = 0xFFFF

		INSN_18187BC64:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal
	System.IAsyncResult BeginInvoke(System.IntPtr data, System.AsyncCallback callback, System.Object object)
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal
	System.Void EndInvoke(System.IAsyncResult result)


