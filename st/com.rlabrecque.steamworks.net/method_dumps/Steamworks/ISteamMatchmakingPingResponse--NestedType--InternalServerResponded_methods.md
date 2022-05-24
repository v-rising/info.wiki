Type: InternalServerResponded


	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded
	System.Void Invoke(System.IntPtr thisptr, Steamworks.gameserveritem_t server)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_181D19E18
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_181D19BDE
        endif
		throw new System.ExecutionEngineException()

		INSN_181D19BDE:

		if (local9 == 0)
            goto INSN_181D19C04
        endif

		if ( != 2)
            goto INSN_181D19DE5
        endif

		INSN_181D19C04:

		if ( == 0)
            goto INSN_181D19DE5
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_181D19DE5
        endif
		  = local10.

		if (thisptr != 1)
            goto INSN_181D19DE5
        endif

		if ( == 0)
            goto INSN_181D19DE5
        endif

		if (local10 == 0)
            goto INSN_181D19D2F
        endif

		if (local10 == 0)
            goto INSN_181D19CFA
        endif
		ulong local11 = 0

		if (local11 >= server)
            goto INSN_181D19CA7
        endif
		local11 += local11

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_181D19CDE
        endif
		local11 += 1

		INSN_181D19CA7:
		  = local11.

		INSN_181D19CDE:
		thisptr += thisptr
		 += 312
		 += 

		INSN_181D19CFA:
		 += 20
		 += constant14

		INSN_181D19D2F:

		if (constant14 == 0)
            goto INSN_181D19DBA
        endif
		ulong local12 = 0

		if (local12 >= constant13)
            goto INSN_181D19D79
        endif
		local12 += local12
		local12 += 1

		INSN_181D19D79:
		server += server
		 += 312
		 += 

		INSN_181D19DBA:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181D19DE5:
		local6 += 1

		INSN_181D19E18:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded
	System.IAsyncResult BeginInvoke(System.IntPtr thisptr, Steamworks.gameserveritem_t server, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded
	System.Void EndInvoke(System.IAsyncResult result)


