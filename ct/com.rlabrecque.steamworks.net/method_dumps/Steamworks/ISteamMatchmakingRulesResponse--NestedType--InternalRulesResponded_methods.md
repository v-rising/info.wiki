Type: InternalRulesResponded


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse/InternalRulesResponded
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse/InternalRulesResponded
	System.Void Invoke(System.IntPtr thisptr, System.IntPtr pchRule, System.IntPtr pchValue)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local6 = 1
		endif
        
		ulong local7 = 0

		if (local6 == 0)
            goto INSN_180CE1B85
        endif
		System.Int64 local9 = 0xFFFF

		if ( != local9)
            goto INSN_180CE194E
        endif
		throw new System.ExecutionEngineException()

		INSN_180CE194E:

		if (local10 == 0)
            goto INSN_180CE1977
        endif

		if ( != 3)
            goto INSN_180CE1B45
        endif
		pchRule = pchValue
		thisptr = pchRule

		INSN_180CE1977:

		if ( == 0)
            goto INSN_180CE1B45
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_180CE1B45
        endif
		  = local11.

		if (thisptr != 1)
            goto INSN_180CE1B45
        endif

		if ( == 0)
            goto INSN_180CE1B45
        endif

		if (local11 == 0)
            goto INSN_180CE1A82
        endif

		if (local11 == 0)
            goto INSN_180CE1A6F
        endif
		ulong local12 = 0

		if (local12 >= pchRule)
            goto INSN_180CE1A17
        endif
		local12 += local12

		if (constant12 == )
            goto INSN_180CE1A53
        endif
		local12 += 1

		INSN_180CE1A17:
		  = local12.

		INSN_180CE1A53:
		thisptr += thisptr
		 += 312
		 += 

		INSN_180CE1A6F:
		 += 20
		 += constant14

		INSN_180CE1A82:

		if (constant14 == 0)
            goto INSN_180CE1B12
        endif
		ulong local13 = 0

		if (local13 >= constant13)
            goto INSN_180CE1AC9
        endif
		local13 += local13

		if (constant16 == constant14)
            goto INSN_180CE1AF6
        endif
		local13 += 1

		INSN_180CE1AC9:

		INSN_180CE1AF6:
		pchRule += pchRule
		 += 312
		 += 

		INSN_180CE1B12:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180CE1B45:
		local7 += 1

		INSN_180CE1B85:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse/InternalRulesResponded
	System.IAsyncResult BeginInvoke(System.IntPtr thisptr, System.IntPtr pchRule, System.IntPtr pchValue, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingRulesResponse/InternalRulesResponded
	System.Void EndInvoke(System.IAsyncResult result)


