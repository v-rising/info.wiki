Type: SOUND_PCMSETPOS_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMSETPOS_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMSETPOS_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr sound, System.Int32 subsound, System.UInt32 position, FMOD.TIMEUNIT postype)
		System.Delegate[] delegates = this.delegates
		ulong local6 = 0

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_182FF9E44
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_182FF9BCE
        endif
		throw new System.ExecutionEngineException()

		INSN_182FF9BCE:

		if (local13 == 0)
            goto INSN_182FF9BFC
        endif

		if ( != 4)
            goto INSN_182FF9DE1
        endif

		INSN_182FF9BFC:

		if (local12 == 0)
            goto INSN_182FF9DE1
        endif
		System.Int64 local14 = 0xFFFF

		if (local11.method_info == local14)
            goto INSN_182FF9DE1
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (sound != 1)
            goto INSN_182FF9DE1
        endif

		if ( == 0)
            goto INSN_182FF9DE1
        endif

		if (constant9 == 0)
            goto INSN_182FF9D0A
        endif

		if (constant9 == 0)
            goto INSN_182FF9CF7
        endif
		ulong local16 = 0

		if (local16 >= local18)
            goto INSN_182FF9C97
        endif
		local16 += local16

		if (local16 == local18)
            goto INSN_182FF9CDB
        endif
		local16 += 1

		INSN_182FF9C97:
		  = local16.

		INSN_182FF9CDB:
		sound += sound
		 += 312
		 += constant14

		INSN_182FF9CF7:
		 += 20
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182FF9D0A:

		if (constant18 == 0)
            goto INSN_182FF9DA8
        endif
		ulong local20 = 0

		if (local20 >= local21)
            goto INSN_182FF9D57
        endif
		local20 += local20

		if (local20 == local21)
            goto INSN_182FF9D8C
        endif
		local20 += 1

		INSN_182FF9D57:
		  = local20.

		INSN_182FF9D8C:
		sound += sound
		 += 312
		 += constant20

		INSN_182FF9DA8:

		INSN_182FF9DE1:
		local6 += 1
		return constant22

		INSN_182FF9E44:
		return position



	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMSETPOS_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr sound, System.Int32 subsound, System.UInt32 position, FMOD.TIMEUNIT postype, System.AsyncCallback callback, System.Object object)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.SOUND_PCMSETPOS_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


