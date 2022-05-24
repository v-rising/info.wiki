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
            goto INSN_181A20FDF
        endif
		System.Int64 local6 = 0xFFFF

		if ( != local6)
            goto INSN_181A20E1F
        endif
		throw new System.ExecutionEngineException()

		INSN_181A20E1F:

		if (local7 == 0)
            goto INSN_181A20E48
        endif

		if (this == 1)
            goto INSN_181A20FB7
        endif

		INSN_181A20E48:

		if (this == 1)
            goto INSN_181A20F07
        endif
		System.Int64 local8 = 0xFFFF

		if ( == local8)
            goto INSN_181A20FB7
        endif

		if ( == 0)
            goto INSN_181A20FB7
        endif

		if (local8 == 0)
            goto INSN_181A20EC2
        endif

		if (local8 == 0)
            goto INSN_181A20E97
        endif

		INSN_181A20E97:
		this += this
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181A20EC2:

		if (constant11 == 0)
            goto INSN_181A20EE5
        endif

		INSN_181A20EE5:
		local8 += local8

		[instruction error - managed method being called is null]

		INSN_181A20F07:

		if ( == 0)
            goto INSN_181A20FB7
        endif
		System.Int64 local9 = 0xFFFF

		if ( == local9)
            goto INSN_181A20E38
        endif
		  = local9.

		if (data != 1)
            goto INSN_181A20E38
        endif

		if ( == 0)
            goto INSN_181A20E38
        endif

		if (local9 == 0)
            goto INSN_181A20F72
        endif

		if (local9 == 0)
            goto INSN_181A20F6B
        endif

		INSN_181A20F6B:

		INSN_181A20F72:

		if (local9 == 0)
            goto INSN_181A20F95
        endif

		INSN_181A20F95:
		local9 += local9

		INSN_181A20FB7:
		local5 += 1
		System.Int64 local10 = 0xFFFF

		INSN_181A20FDF:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback
	System.IAsyncResult BeginInvoke(Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo data, System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback
	System.Void EndInvoke(System.IAsyncResult result)


