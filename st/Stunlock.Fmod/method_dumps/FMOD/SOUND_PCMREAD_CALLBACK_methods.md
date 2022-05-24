Type: SOUND_PCMREAD_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMREAD_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMREAD_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr sound, System.IntPtr data, System.UInt32 datalen)
		System.Delegate[] delegates = this.delegates
		ulong local5 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local7 = 1
		endif
        

		if (local7 == 0)
            goto INSN_1815DE4F1
        endif
		System.Int64 local9 = 0xFFFF
		System.Delegate local10 = delegates[1]
		System.Delegate local11 = delegates[0]

		if (local10.method_info != local9)
            goto INSN_1815DE2AE
        endif
		throw new System.ExecutionEngineException()

		INSN_1815DE2AE:

		if (local12 == 0)
            goto INSN_1815DE2D7
        endif

		if ( != 3)
            goto INSN_1815DE4A3
        endif

		INSN_1815DE2D7:

		if (local11 == 0)
            goto INSN_1815DE4A3
        endif
		System.Int64 local13 = 0xFFFF

		if (local10.method_info == local13)
            goto INSN_1815DE4A3
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (sound != 1)
            goto INSN_1815DE4A3
        endif

		if ( == 0)
            goto INSN_1815DE4A3
        endif

		if (constant8 == 0)
            goto INSN_1815DE3E2
        endif

		if (constant8 == 0)
            goto INSN_1815DE3CF
        endif
		ulong local15 = 0

		if (local15 >= local17)
            goto INSN_1815DE377
        endif
		local15 += local15

		if (local15 == local17)
            goto INSN_1815DE3B3
        endif
		local15 += 1

		INSN_1815DE377:
		  = local15.

		INSN_1815DE3B3:
		sound += sound
		 += 312
		 += constant13

		INSN_1815DE3CF:
		 += 20
		 += constant16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815DE3E2:

		if (constant17 == 0)
            goto INSN_1815DE472
        endif
		ulong local18 = 0

		if (local18 >= local19)
            goto INSN_1815DE429
        endif
		local18 += local18

		if (local18 == local19)
            goto INSN_1815DE456
        endif
		local18 += 1

		INSN_1815DE429:
		  = local18.

		INSN_1815DE456:
		sound += sound
		 += 312
		 += constant19

		INSN_1815DE472:

		INSN_1815DE4A3:
		local5 += 1
		return constant21

		INSN_1815DE4F1:
		return data



	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMREAD_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr sound, System.IntPtr data, System.UInt32 datalen, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMREAD_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


