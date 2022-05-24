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
            goto INSN_18374DFBD
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_18374DBBE
        endif
		throw new System.ExecutionEngineException()

		INSN_18374DBBE:

		if (local10 == 0)
            goto INSN_18374DBEF
        endif

		if (local9 == 3)
            goto INSN_18374DF7F
        endif

		INSN_18374DBEF:

		if (local9 == 3)
            goto INSN_18374DDB4
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_18374DF7F
        endif

		if ( == 0)
            goto INSN_18374DF7F
        endif

		if (local11 == 0)
            goto INSN_18374DCF5
        endif

		if (local11 == 0)
            goto INSN_18374DCC5
        endif

		if (local7 >= local12)
            goto INSN_18374DC77
        endif
		local7 += local7

		if (local7 == local12)
            goto INSN_18374DCA9
        endif
		local7 += 1

		INSN_18374DC77:
		  = local7.

		INSN_18374DCA9:
		nScore += nScore
		local7 += 312
		local7 += constant11

		INSN_18374DCC5:
		 += constant15
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18374DCF5:

		if (constant14 == 0)
            goto INSN_18374DD8B
        endif

		if (local7 >= local13)
            goto INSN_18374DD39
        endif
		local7 += local7

		if (local7 == local13)
            goto INSN_18374DD5C
        endif
		local7 += 1

		INSN_18374DD39:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18374DD5C:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18374DD8B:

		INSN_18374DDB4:

		if ( == 0)
            goto INSN_18374DF7F
        endif
		System.Int64 local14 = 0xFFFF

		if ( == local14)
            goto INSN_18374DBD7
        endif
		  = local14.

		if (pchName != 1)
            goto INSN_18374DBD7
        endif

		if ( == 0)
            goto INSN_18374DBD7
        endif

		if (local14 == 0)
            goto INSN_18374DEBF
        endif

		if (local14 == 0)
            goto INSN_18374DEAC
        endif
		ulong local15 = 0

		if (local15 >= local16)
            goto INSN_18374DE57
        endif
		local15 += local15

		if (local15 == local16)
            goto INSN_18374DE90
        endif
		local15 += 1

		INSN_18374DE57:
		  = local15.
		ulong local17 = 0

		INSN_18374DE90:
		pchName += pchName
		local17 += 312
		local17 += constant17

		INSN_18374DEAC:
		local17 += 20
		local17 += local17

		INSN_18374DEBF:

		if (local17 == 0)
            goto INSN_18374DF4F
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_18374DF09
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_18374DF33
        endif
		local18 += 1

		INSN_18374DF09:
		  = local17.
		ulong local20 = 0

		INSN_18374DF33:
		nScore += nScore
		local20 += 312
		local20 += constant17

		INSN_18374DF4F:

		INSN_18374DF7F:
		local7 += 1

		INSN_18374DFBD:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
	System.IAsyncResult BeginInvoke(System.String pchName, System.Int32 nScore, System.Single flTimePlayed, System.AsyncCallback callback, System.Object object)
		return Single



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/AddPlayerToList
	System.Void EndInvoke(System.IAsyncResult result)


