Type: LogOutputCallback


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback
	System.Void Invoke(Stunlock.Network.Steam.Wrapper.LogSource logSource, Steamworks.ESteamNetworkingSocketsDebugOutputType level, System.IntPtr messagePtr)
		System.Delegate[] delegates = this.delegates
		System.Int32 local5 = level.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        
		ulong local8 = 0

		if (local7 == 0)
            goto INSN_18446BF06
        endif
		System.Int64 local10 = 0xFFFF

		if ( != local10)
            goto INSN_18446BC7E
        endif
		throw new System.ExecutionEngineException()

		INSN_18446BC7E:

		if (local11 == 0)
            goto INSN_18446BCC3
        endif

		if ( != 3)
            goto INSN_18446BCA7
        endif

		INSN_18446BCA7:

		INSN_18446BCC3:

		if ( == 0)
            goto INSN_18446BEC7
        endif
		System.Int64 local12 = 0xFFFF

		if ( == local12)
            goto INSN_18446BCA7
        endif
		  = local12.

		if (constant7 != 1)
            goto INSN_18446BCA7
        endif

		if ( == 0)
            goto INSN_18446BCA7
        endif

		if (local12 == 0)
            goto INSN_18446BDEE
        endif

		if (local12 == 0)
            goto INSN_18446BDB2
        endif
		ulong local13 = 0

		if (local13 >= local5)
            goto INSN_18446BD57
        endif
		local13 += local13

		if (constant15 == )
            goto INSN_18446BD96
        endif
		local13 += 1

		INSN_18446BD57:
		  = local13.

		INSN_18446BD96:
		 += constant14
		local12 += 312
		local12 += 

		INSN_18446BDB2:
		local13 += 20
		local13 += local13

		INSN_18446BDEE:

		if (local12 == 0)
            goto INSN_18446BE95
        endif
		ulong local14 = 0

		if (local14 >= constant19)
            goto INSN_18446BE49
        endif
		local14 += local14

		if (constant22 == local12)
            goto INSN_18446BE79
        endif
		local14 += 1

		INSN_18446BE49:
		  = local12.

		INSN_18446BE79:
		local5 += local5
		 += 312
		 += 

		INSN_18446BE95:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18446BEC7:
		local8 += 1

		INSN_18446BF06:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback
	System.IAsyncResult BeginInvoke(Stunlock.Network.Steam.Wrapper.LogSource logSource, Steamworks.ESteamNetworkingSocketsDebugOutputType level, System.IntPtr messagePtr, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback
	System.Void EndInvoke(System.IAsyncResult result)


