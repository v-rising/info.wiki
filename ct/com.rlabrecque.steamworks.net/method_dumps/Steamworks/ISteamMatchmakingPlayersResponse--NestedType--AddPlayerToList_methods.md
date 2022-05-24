Type: AddPlayerToList


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
	System.Void Invoke(System.String pchName, System.Int32 nScore, System.Single flTimePlayed)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_184F0952D
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_184F0912E
        endif
		throw new System.ExecutionEngineException()

		INSN_184F0912E:

		if (local10 == 0)
            goto INSN_184F0915F
        endif

		if (local9 == 3)
            goto INSN_184F094EF
        endif

		INSN_184F0915F:

		if (local9 == 3)
            goto INSN_184F09324
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_184F094EF
        endif

		if ( == 0)
            goto INSN_184F094EF
        endif

		if (local11 == 0)
            goto INSN_184F09265
        endif

		if (local11 == 0)
            goto INSN_184F09235
        endif

		if (local7 >= local12)
            goto INSN_184F091E7
        endif
		local7 += local7

		if (local7 == local12)
            goto INSN_184F09219
        endif
		local7 += 1

		INSN_184F091E7:
		  = local7.

		INSN_184F09219:
		nScore += nScore
		local7 += 312
		local7 += constant11

		INSN_184F09235:
		 += constant15
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184F09265:

		if (constant14 == 0)
            goto INSN_184F092FB
        endif

		if (local7 >= local13)
            goto INSN_184F092A9
        endif
		local7 += local7

		if (local7 == local13)
            goto INSN_184F092CC
        endif
		local7 += 1

		INSN_184F092A9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184F092CC:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_184F092FB:

		INSN_184F09324:

		if ( == 0)
            goto INSN_184F094EF
        endif
		System.Int64 local14 = 0xFFFF

		if ( == local14)
            goto INSN_184F09147
        endif
		  = local14.

		if (pchName != 1)
            goto INSN_184F09147
        endif

		if ( == 0)
            goto INSN_184F09147
        endif

		if (local14 == 0)
            goto INSN_184F0942F
        endif

		if (local14 == 0)
            goto INSN_184F0941C
        endif
		ulong local15 = 0

		if (local15 >= local16)
            goto INSN_184F093C7
        endif
		local15 += local15

		if (local15 == local16)
            goto INSN_184F09400
        endif
		local15 += 1

		INSN_184F093C7:
		  = local15.
		ulong local17 = 0

		INSN_184F09400:
		pchName += pchName
		local17 += 312
		local17 += constant17

		INSN_184F0941C:
		local17 += 20
		local17 += local17

		INSN_184F0942F:

		if (local17 == 0)
            goto INSN_184F094BF
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_184F09479
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_184F094A3
        endif
		local18 += 1

		INSN_184F09479:
		  = local17.
		ulong local20 = 0

		INSN_184F094A3:
		nScore += nScore
		local20 += 312
		local20 += constant17

		INSN_184F094BF:

		INSN_184F094EF:
		local7 += 1

		INSN_184F0952D:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
	System.IAsyncResult BeginInvoke(System.String pchName, System.Int32 nScore, System.Single flTimePlayed, System.AsyncCallback callback, System.Object object)
		return Single



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
	System.Void EndInvoke(System.IAsyncResult result)


