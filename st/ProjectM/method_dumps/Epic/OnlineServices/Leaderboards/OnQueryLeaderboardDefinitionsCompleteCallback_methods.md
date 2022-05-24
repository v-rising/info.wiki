Type: OnQueryLeaderboardDefinitionsCompleteCallback


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.Void Invoke(Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInfo data)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_181A1EFEB
        endif
		System.Int64 local7 = 0xFFFF

		if ( != local7)
            goto INSN_181A1ED0E
        endif
		throw new System.ExecutionEngineException()

		INSN_181A1ED0E:

		if (local8 == 0)
            goto INSN_181A1ED37
        endif

		if (this == 1)
            goto INSN_181A1EFBE
        endif

		INSN_181A1ED37:

		if (this == 1)
            goto INSN_181A1EDF2
        endif

		if ( == local7)
            goto INSN_181A1EFBE
        endif

		if ( == 0)
            goto INSN_181A1EFBE
        endif

		if (local8 == 0)
            goto INSN_181A1EDAC
        endif

		if (local8 == 0)
            goto INSN_181A1ED81
        endif

		INSN_181A1ED81:
		this += this
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181A1EDAC:

		if (constant11 == 0)
            goto INSN_181A1EDCF
        endif

		INSN_181A1EDCF:
		 += 312
		 += local8
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181A1EDF2:

		if ( == 0)
            goto INSN_181A1EFBE
        endif

		if ( == local7)
            goto INSN_181A1ED27
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (data != 1)
            goto INSN_181A1ED27
        endif

		if ( == 0)
            goto INSN_181A1ED27
        endif

		if (constant11 == 0)
            goto INSN_181A1EF09
        endif

		if (constant11 == 0)
            goto INSN_181A1EED7
        endif
		ulong local9 = 0

		if (local9 >= constant13)
            goto INSN_181A1EE87
        endif
		local9 += local9

		if ( == null)
            goto INSN_181A1EEBB
        endif
		local9 += 1

		INSN_181A1EE87:
		  = local9.
		System.Int64 local10 = 0xFFFF

		INSN_181A1EEBB:
		data += data
		local10 += 312
		local10 += 

		INSN_181A1EED7:
		local10 += 20
		local10 += local10
		System.Int64 local11 = 0xFFFF

		INSN_181A1EF09:

		if (local10 == 0)
            goto INSN_181A1EF97
        endif
		ulong local12 = 0

		if (local12 >= )
            goto INSN_181A1EF59
        endif
		local12 += local12
		local12 += 1

		INSN_181A1EF59:
		  = local10.
		System.Int64 local13 = 0xFFFF
		local11 += local11
		local13 += 312
		local13 += 

		INSN_181A1EF97:
		local13 += local13

		INSN_181A1EFBE:
		local5 += 1

		INSN_181A1EFEB:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.IAsyncResult BeginInvoke(Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInfo data, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback
	System.Void EndInvoke(System.IAsyncResult result)


