Type: InternalAddPlayerToList


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/InternalAddPlayerToList
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/InternalAddPlayerToList
	System.Void Invoke(System.IntPtr thisptr, System.IntPtr pchName, System.Int32 nScore, System.Single flTimePlayed)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        
		ulong local8 = 0

		if (local7 == 0)
            goto INSN_1837550C4
        endif
		System.Int64 local10 = 0xFFFF

		if ( != local10)
            goto INSN_183754E5E
        endif
		throw new System.ExecutionEngineException()

		INSN_183754E5E:

		if (local11 == 0)
            goto INSN_183754E8C
        endif

		if ( != 4)
            goto INSN_183755076
        endif
		thisptr = pchName

		INSN_183754E8C:

		if ( == 0)
            goto INSN_183755076
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_183755076
        endif
		  = local12.

		if (thisptr != 1)
            goto INSN_183755076
        endif

		if ( == 0)
            goto INSN_183755076
        endif

		if (local12 == 0)
            goto INSN_183754F9B
        endif

		if (local12 == 0)
            goto INSN_183754F88
        endif
		ulong local13 = 0

		if (local13 >= nScore)
            goto INSN_183754F27
        endif
		local13 += local13

		if (constant13 == )
            goto INSN_183754F6C
        endif
		local13 += 1

		INSN_183754F27:
		  = local13.

		INSN_183754F6C:
		thisptr += thisptr
		 += 312
		 += 

		INSN_183754F88:
		 += 20
		 += constant15

		INSN_183754F9B:

		if (constant15 == 0)
            goto INSN_18375503B
        endif
		ulong local15 = 0

		if (local15 >= constant14)
            goto INSN_183754FE9
        endif
		local15 += local15

		if (constant17 == constant15)
            goto INSN_18375501F
        endif
		local15 += 1

		INSN_183754FE9:

		INSN_18375501F:
		pchName += pchName
		 += 312
		 += 

		INSN_18375503B:
		 += constant18

		[instruction error - managed method being called is null]

		INSN_183755076:
		local8 += 1

		INSN_1837550C4:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/InternalAddPlayerToList
	System.IAsyncResult BeginInvoke(System.IntPtr thisptr, System.IntPtr pchName, System.Int32 nScore, System.Single flTimePlayed, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPlayersResponse/InternalAddPlayerToList
	System.Void EndInvoke(System.IAsyncResult result)


