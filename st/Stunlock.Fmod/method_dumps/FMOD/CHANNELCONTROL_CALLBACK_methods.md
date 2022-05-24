Type: CHANNELCONTROL_CALLBACK


	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	FMOD.RESULT Invoke(System.IntPtr channelcontrol, FMOD.CHANNELCONTROL_TYPE controltype, FMOD.CHANNELCONTROL_CALLBACK_TYPE callbacktype, System.IntPtr commanddata1, System.IntPtr commanddata2)
		System.Delegate[] delegates = this.delegates
		System.Int32 local7 = callbacktype.value__
		ulong local8 = 0
		System.Int32 local9 = controltype.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local11 = 1
		endif
        

		if (local11 == 0)
            goto INSN_1815B70F3
        endif
		System.Int64 local13 = 0xFFFF
		System.Delegate local14 = delegates[1]
		System.Delegate local15 = delegates[0]

		if (local14.method_info != local13)
            goto INSN_1815B6E5E
        endif
		throw new System.ExecutionEngineException()

		INSN_1815B6E5E:

		if (local16 == 0)
            goto INSN_1815B6E91
        endif

		if ( != 5)
            goto INSN_1815B708B
        endif

		INSN_1815B6E91:

		if (local15 == 0)
            goto INSN_1815B708B
        endif
		System.Int64 local18 = 0xFFFF

		if (local14.method_info == local18)
            goto INSN_1815B708B
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (channelcontrol != 1)
            goto INSN_1815B708B
        endif

		if (constant12 == 0)
            goto INSN_1815B6FAF
        endif

		if (constant12 == 0)
            goto INSN_1815B6F9C
        endif
		ulong local20 = 0

		if (local20 >= local22)
            goto INSN_1815B6F37
        endif
		local20 += local20

		if (local20 == local22)
            goto INSN_1815B6F80
        endif
		local20 += 1

		INSN_1815B6F37:
		  = local20.

		INSN_1815B6F80:
		 += constant19
		 += 312
		 += constant17

		INSN_1815B6F9C:
		 += 20
		 += constant19
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1815B6FAF:

		if (constant21 == 0)
            goto INSN_1815B704D
        endif
		ulong local25 = 0

		if (local25 >= local26)
            goto INSN_1815B6FF7
        endif
		local25 += local25

		if (local25 == local26)
            goto INSN_1815B7031
        endif
		local25 += 1

		INSN_1815B6FF7:
		  = local25.

		INSN_1815B7031:
		 += constant25
		 += 312
		 += constant23

		INSN_1815B704D:

		INSN_1815B708B:
		local8 += 1
		return constant25

		INSN_1815B70F3:
		return local7



	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	System.IAsyncResult BeginInvoke(System.IntPtr channelcontrol, FMOD.CHANNELCONTROL_TYPE controltype, FMOD.CHANNELCONTROL_CALLBACK_TYPE callbacktype, System.IntPtr commanddata1, System.IntPtr commanddata2, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: FMOD.CHANNELCONTROL_CALLBACK
	FMOD.RESULT EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


