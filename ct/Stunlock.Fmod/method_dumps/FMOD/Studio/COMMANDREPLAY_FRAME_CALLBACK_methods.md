Type: COMMANDREPLAY_FRAME_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr replay, System.Int32 commandindex, System.Single currenttime, System.IntPtr userdata)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_182FD32D3
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_182FD305E
        endif
		throw new System.ExecutionEngineException()

		INSN_182FD305E:

		if (local13 == 0)
            goto INSN_182FD308C
        endif

		if ( != 4)
            goto INSN_182FD3275
        endif

		INSN_182FD308C:

		if (local12 == 0)
            goto INSN_182FD3275
        endif
		System.Int64 local14 = 0xFFFF

		if (local11.method_info == local14)
            goto INSN_182FD3275
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (replay != 1)
            goto INSN_182FD3275
        endif

		if ( == 0)
            goto INSN_182FD3275
        endif

		if (constant9 == 0)
            goto INSN_182FD319A
        endif

		if (constant9 == 0)
            goto INSN_182FD3187
        endif
		ulong local16 = 0

		if (local16 >= local18)
            goto INSN_182FD3127
        endif
		local16 += local16

		if (local16 == local18)
            goto INSN_182FD316B
        endif
		local16 += 1

		INSN_182FD3127:
		  = local16.

		INSN_182FD316B:
		replay += replay
		 += 312
		 += constant14

		INSN_182FD3187:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FD319A:

		if (constant18 == 0)
            goto INSN_182FD323A
        endif
		ulong local20 = 0

		if (local20 >= local21)
            goto INSN_182FD31E9
        endif
		local20 += local20

		if (local20 == local21)
            goto INSN_182FD321E
        endif
		local20 += 1

		INSN_182FD31E9:
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FD321E:
		commandindex += commandindex
		 += 312
		 += constant20

		INSN_182FD323A:

		INSN_182FD3275:
		local6 += 1
		return constant22

		INSN_182FD32D3:
		return commandindex



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr replay, System.Int32 commandindex, System.Single currenttime, System.IntPtr userdata, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


