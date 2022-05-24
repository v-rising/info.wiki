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
            goto INSN_1837946B8
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18379447E
        endif
		throw new System.ExecutionEngineException()

		INSN_18379447E:

		if (local9 == 0)
            goto INSN_1837944A4
        endif

		if ( != 2)
            goto INSN_183794685
        endif

		INSN_1837944A4:

		if ( == 0)
            goto INSN_183794685
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_183794685
        endif
		  = local10.

		if (thisptr != 1)
            goto INSN_183794685
        endif

		if ( == 0)
            goto INSN_183794685
        endif

		if (local10 == 0)
            goto INSN_1837945CF
        endif

		if (local10 == 0)
            goto INSN_18379459A
        endif
		ulong local11 = 0

		if (local11 >= server)
            goto INSN_183794547
        endif
		local11 += local11

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_18379457E
        endif
		local11 += 1

		INSN_183794547:
		  = local11.

		INSN_18379457E:
		thisptr += thisptr
		 += 312
		 += 

		INSN_18379459A:
		 += 20
		 += constant14

		INSN_1837945CF:

		if (constant14 == 0)
            goto INSN_18379465A
        endif
		ulong local12 = 0

		if (local12 >= constant13)
            goto INSN_183794619
        endif
		local12 += local12
		local12 += 1

		INSN_183794619:
		server += server
		 += 312
		 += 

		INSN_18379465A:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183794685:
		local6 += 1

		INSN_1837946B8:
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded
	System.IAsyncResult BeginInvoke(System.IntPtr thisptr, Steamworks.gameserveritem_t server, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: Steamworks.ISteamMatchmakingPingResponse/InternalServerResponded
	System.Void EndInvoke(System.IAsyncResult result)


