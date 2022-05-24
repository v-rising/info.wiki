Type: OnMessageToClientCallback


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback
	System.Void Invoke(Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo data)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local4 = 1
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_180D2D8BF
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_180D2D6FF
        endif
		throw new System.ExecutionEngineException()

		INSN_180D2D6FF:

		if (local7 == 0)
            goto INSN_180D2D728
        endif

		if (this == 1)
            goto INSN_180D2D897
        endif

		INSN_180D2D728:

		if (this == 1)
            goto INSN_180D2D7E7
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_180D2D897
        endif

		if ( == 0)
            goto INSN_180D2D897
        endif

		if (local8 == 0)
            goto INSN_180D2D7A2
        endif

		if (local8 == 0)
            goto INSN_180D2D777
        endif

		INSN_180D2D777:
		this += this
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180D2D7A2:

		if (constant11 == 0)
            goto INSN_180D2D7C5
        endif

		INSN_180D2D7C5:
		local8 += local8

		[instruction error - managed method being called is null]

		INSN_180D2D7E7:

		if ( == 0)
            goto INSN_180D2D897
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_180D2D718
        endif
		  = local9.

		if (data != 1)
            goto INSN_180D2D718
        endif

		if ( == 0)
            goto INSN_180D2D718
        endif

		if (local9 == 0)
            goto INSN_180D2D852
        endif

		if (local9 == 0)
            goto INSN_180D2D84B
        endif

		INSN_180D2D84B:

		INSN_180D2D852:

		if (local9 == 0)
            goto INSN_180D2D875
        endif

		INSN_180D2D875:
		local9 += local9

		INSN_180D2D897:
		local5 += 1
		System.Int64 local10 = 0xFFFF

		INSN_180D2D8BF:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback
	System.IAsyncResult BeginInvoke(Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo data, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback
	System.Void EndInvoke(System.IAsyncResult result)


